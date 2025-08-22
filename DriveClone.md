
# `Drive Clone`  in Google Colab

This guide explains how to copy the entire contents of a shared Google Drive link (file or folder) into a folder named “temp” under your Google Drive using a Python script in Google Colab. The script makes real copies that are owned by the authenticated Google account, so they remain accessible even if the original owner deletes the source.

***

## Overview

- Input: A Google Drive shared link (file or folder).
- Output: Independent copies created under My Drive/temp.
- Platform: Google Colab + Google Drive API v3.
- Handles:
    - Files and folders (recursive).
    - Shortcuts (resolves and copies the target).
    - Shared drives and “Shared with me” items.
- Limitations:
    - If the owner has restricted copying/downloading, copying fails with a 403.
    - Large folders may hit API quotas; the script uses exponential backoff and can be re-run.

***

## Prerequisites

- A Google account with access to the shared link.
- Google Colab notebook.
- Permission to access Google Drive via OAuth during notebook execution.

***

## Quick Start

1. Open a new Google Colab notebook.
2. Paste the full script from the “Script” section into a single cell.
3. Set the SHARED_LINK variable to the Google Drive sharing URL.
4. Run the cell and authorize Drive access when prompted.
5. The script will:
    - Mount your Drive in Colab.
    - Create My Drive/temp if it doesn’t exist.
    - Recursively copy the file/folder into My Drive/temp.

***

## Supported Link Formats

- Folder: https://drive.google.com/drive/folders/<FOLDER_ID>
- File: https://drive.google.com/file/d/<FILE_ID>/view?usp=sharing
- Open: https://drive.google.com/open?id=<ID>
- UC: https://drive.google.com/uc?id=<ID>
- Variants with /u/0/ are also supported.

Raw IDs are accepted if they match the Drive ID pattern.

***

## Script

Paste the following into a Colab cell and run:

```python
#@title Copy shared Google Drive link (file or folder) into "My Drive/temp"
#@markdown Enter a Google Drive shared link (file or folder). The script will copy all contents into "My Drive/temp".
SHARED_LINK = "PASTE_THE_SHARED_LINK_HERE"  #@param {type:"string"}

import re
import time
import json
import sys
from typing import Optional, List, Dict

# 1) Auth and setup
try:
    from google.colab import drive as _colab_drive
    IN_COLAB = True
except:
    IN_COLAB = False

if IN_COLAB:
    _colab_drive.mount('/content/drive')

!pip -q install --upgrade google-api-python-client google-auth-httplib2 google-auth-oauthlib

from google.oauth2.credentials import Credentials
from google.colab import auth as colab_auth
from googleapiclient.discovery import build
from googleapiclient.errors import HttpError

colab_auth.authenticate_user()

# Create Drive service
drive = build('drive', 'v3', cache_discovery=False)

# 2) Helpers for ID parsing and Drive calls
LINK_PATTERNS = [
    # Folder: https://drive.google.com/drive/folders/<id>
    (r'https?://drive\.google\.com/drive/folders/([a-zA-Z0-9_-]+)', 'folder'),
    # File: https://drive.google.com/file/d/<id>/view?usp=sharing
    (r'https?://drive\.google\.com/file/d/([a-zA-Z0-9_-]+)', 'file'),
    # Open?id=<id>
    (r'https?://drive\.google\.com/open\?id=([a-zA-Z0-9_-]+)', 'unknown'),
    # UC?id=<id> or similar
    (r'https?://drive\.google\.com/uc\?id=([a-zA-Z0-9_-]+)', 'file'),
    # Sharing link: https://drive.google.com/drive/u/0/folders/<id> etc.
    (r'https?://drive\.google\.com/drive/u/\d+/folders/([a-zA-Z0-9_-]+)', 'folder'),
]

def extract_id_and_guess_type(link: str):
    for pat, t in LINK_PATTERNS:
        m = re.search(pat, link)
        if m:
            return m.group(1), t
    # Last resort: If user pasted raw ID
    if re.fullmatch(r'[a-zA-Z0-9_-]+', link.strip()):
        return link.strip(), 'unknown'
    raise ValueError("Could not parse a Drive ID from the provided link. Paste a standard Drive sharing URL.")

def get_file_metadata(file_id: str) -> dict:
    return drive.files().get(
        fileId=file_id,
        fields="id, name, mimeType, parents, driveId, owners, permissions, shortcutDetails, capabilities, iconLink",
        supportsAllDrives=True
    ).execute()

def is_folder(meta: dict) -> bool:
    return meta.get('mimeType') == 'application/vnd.google-apps.folder'

def is_shortcut(meta: dict) -> bool:
    return meta.get('mimeType') == 'application/vnd.google-apps.shortcut'

def resolve_shortcut_target(meta: dict) -> Optional[str]:
    sd = meta.get('shortcutDetails')
    if sd and 'targetId' in sd:
        return sd['targetId']
    return None

def list_children(folder_id: str) -> List[dict]:
    query = f"'{folder_id}' in parents and trashed = false"
    items = []
    page_token = None
    while True:
        resp = drive.files().list(
            q=query,
            fields="nextPageToken, files(id,name,mimeType,shortcutDetails)",
            includeItemsFromAllDrives=True,
            supportsAllDrives=True,
            pageToken=page_token,
            pageSize=1000
        ).execute()
        items.extend(resp.get('files', []))
        page_token = resp.get('nextPageToken')
        if not page_token:
            break
    return items

def get_or_create_temp_folder_id() -> str:
    # Find "temp" in My Drive; if not exists, create it.
    q = "name = 'temp' and mimeType = 'application/vnd.google-apps.folder' and 'root' in parents and trashed = false"
    resp = drive.files().list(
        q=q,
        fields="files(id,name)",
        supportsAllDrives=True,
        includeItemsFromAllDrives=True
    ).execute()
    files = resp.get('files', [])
    if files:
        return files[0]['id']
    # Create in My Drive (root)
    meta = {
        'name': 'temp',
        'mimeType': 'application/vnd.google-apps.folder',
        'parents': ['root']
    }
    folder = drive.files().create(
        body=meta,
        fields="id",
        supportsAllDrives=True
    ).execute()
    return folder['id']

def create_folder(name: str, parent_id: str) -> str:
    meta = {
        'name': name,
        'mimeType': 'application/vnd.google-apps.folder',
        'parents': [parent_id]
    }
    folder = drive.files().create(
        body=meta,
        fields="id",
        supportsAllDrives=True
    ).execute()
    return folder['id']

def copy_file(file_id: str, new_name: str, parent_id: str, retries: int = 7) -> Optional[str]:
    body = {
        'name': new_name,
        'parents': [parent_id]
    }
    delay = 1.0
    for i in range(retries):
        try:
            copied = drive.files().copy(
                fileId=file_id,
                body=body,
                fields="id",
                supportsAllDrives=True
            ).execute()
            return copied['id']
        except HttpError as e:
            status = getattr(e, 'status_code', None) or (e.resp.status if hasattr(e, 'resp') else None)
            if status in (403, 429, 500, 503):
                # Quota or transient error; backoff
                time.sleep(delay)
                delay = min(60.0, delay * 2)
            else:
                print(f"Failed copying {file_id}: {e}")
                return None
    print(f"Failed copying {file_id}: retries exhausted.")
    return None

def sanitize_name(name: str) -> str:
    # Basic sanitization for file system-like names
    return name.replace('/', '／')

def recursive_copy(src_id: str, dst_parent_id: str):
    meta = get_file_metadata(src_id)

    # Resolve shortcuts
    if is_shortcut(meta):
        tgt = resolve_shortcut_target(meta)
        if not tgt:
            print(f"Skipping shortcut {meta.get('name')} (no target)")
            return
        print(f"Resolving shortcut: {meta.get('name')} -> target {tgt}")
        meta = get_file_metadata(tgt)

    if is_folder(meta):
        folder_name = sanitize_name(meta['name'])
        new_folder_id = create_folder(folder_name, dst_parent_id)
        print(f"Folder: {meta['name']} -> created '{folder_name}' [{new_folder_id}]")
        children = list_children(meta['id'])
        for c in children:
            item_id = c['id']
            if c.get('mimeType') == 'application/vnd.google-apps.shortcut':
                # Resolve child shortcut
                tgt = c.get('shortcutDetails', {}).get('targetId')
                if tgt:
                    recursive_copy(tgt, new_folder_id)
                else:
                    print(f"Skipping shortcut {c.get('name')} (no target)")
            elif c.get('mimeType') == 'application/vnd.google-apps.folder':
                recursive_copy(item_id, new_folder_id)
            else:
                new_id = copy_file(item_id, sanitize_name(c['name']), new_folder_id)
                print(f"  File: {c['name']} -> copy id {new_id}")
    else:
        # Single file case: copy into dst_parent_id
        new_id = copy_file(meta['id'], sanitize_name(meta['name']), dst_parent_id)
        print(f"File: {meta['name']} -> copy id {new_id}")

# 3) Main
if not SHARED_LINK.strip():
    print("Please set SHARED_LINK to a Google Drive shared URL.")
    sys.exit(0)

try:
    src_id, guess = extract_id_and_guess_type(SHARED_LINK.strip())
except Exception as e:
    print(str(e))
    raise

# Validate access and resolve actual type
try:
    meta = get_file_metadata(src_id)
except HttpError as e:
    print("Cannot access the shared item. Ensure the link grants viewer access and copying is allowed.")
    raise

# Create or reuse My Drive/temp
dest_temp_id = get_or_create_temp_folder_id()
print(f"Destination folder: My Drive/temp [{dest_temp_id}]")

# Start copy
recursive_copy(src_id, dest_temp_id)

print("Done.")
```


***

## How It Works

1. Authentication
    - Uses OAuth in Colab to access the Google Drive API on behalf of the signed-in user.
2. Link Parsing
    - Extracts the file or folder ID from common Google Drive sharing URL formats.
3. Destination Setup
    - Creates a folder named temp in the root of My Drive if it doesn’t already exist.
4. Copy Logic
    - For files: Calls Drive API files.copy into the destination folder.
    - For folders: Recursively creates subfolders and copies files.
    - For shortcuts: Resolves the target and copies the actual item.
5. Reliability
    - Implements exponential backoff for 403/429/5xx responses to handle quotas and transient errors.
    - Can be re-run safely; may create duplicates unless dedup logic is added.

***

## Error Handling \& Troubleshooting

- 403 Forbidden:
    - The owner may have disabled copying/downloading.
    - The file is protected by domain policy or restricted sharing settings.
    - Try confirming that the sharing link allows Viewer access and copying.
- 404 Not Found:
    - The link is invalid or the resource was deleted.
    - Ensure the correct sharing URL or raw ID is provided.
- Rate Limits / Quotas:
    - The script waits and retries automatically.
    - For very large folders, consider running at off-peak times or in batches.

***

## Customization

- Destination folder name:
    - Change 'temp' inside get_or_create_temp_folder_id() to another name.
- Export Google Docs/Sheets/Slides:
    - Instead of files.copy, use files.export for specific MIME types if you want PDFs/Office formats.
- Deduplication:
    - Maintain a map of destination names/IDs to skip already copied items.
- Parallelism:
    - Possible with threading or asyncio, but risk hitting rate limits faster.

***

## Security \& Privacy

- OAuth consent is limited to the current Colab session and the authenticated Google account.
- The script only accesses Drive data necessary for copying.
- Remove the notebook or clear outputs if the link or IDs are sensitive.

***

## Usage Examples

- Copy a shared folder:
    - SHARED_LINK = "https://drive.google.com/drive/folders/1AbCdEfGhIjKlMnOpQrStUvWxYz"
- Copy a shared file:
    - SHARED_LINK = "https://drive.google.com/file/d/1AbCdEfGhIjKlMnOpQrStUvWxYz/view?usp=sharing"

***

## FAQ

- Q: Does this avoid download/re-upload via my local machine?
    - A: Yes, copying happens within Google Drive via the API on Google’s servers.
- Q: Will my copies remain if the original is deleted?
    - A: Yes. The script creates new files owned by the authenticated account.
- Q: Can it copy from Shared drives?
    - A: Yes, supportsAllDrives is enabled. The authenticated account must have access.
- Q: Can it bypass download/copy restrictions?
    - A: No. If the owner disallows copying/downloading, Drive will return 403, and the operation is blocked.

***

## License

This documentation and script are provided as-is, without warranty. Use within Google’s API Terms and respect content owners’ sharing policies.

