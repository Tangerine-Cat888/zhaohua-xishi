# Privacy

The plugin does not send telemetry, journal content or reflections to a server.
Review and bookshelf lists use Markdown files in the selected source folder. Reviews and monthly books follow the subfolder setting. Folder-based books include nested notes under each child folder and skip notes directly in the source folder.
The cover picker lists folders and supported images one level at a time, starting when you open the picker. Browsing another folder keeps your current cover.
Settings, draft reflections and review history are stored in the vault's plugin data.json.
Saving a reflection appends it to the configured daily note. The original journal is not modified.
Obsidian's native Markdown renderer may load remote images or embedded resources already present in your notes.
Vault sync and backup tools may copy plugin data along with the vault.

Offline licensing stores a non-extractable signing credential and the device license in local application IndexedDB, outside normal vault sync.
A device request code is a SHA-256 fingerprint of the installation's public key; it contains no diary content, hardware serial number, account name or file path.
The user explicitly sends that code to the seller. The seller retains the order reference and issuance record locally.
No license or telemetry requests are sent by the plugin.
Reinstalling or clearing app storage may invalidate activation; copying the full application environment may defeat software-only device binding.

The plugin writes to the clipboard only when you choose to copy a device request code, the author's contact information, or a formatted article. It never polls the clipboard. When you paste into the image layout canvas, the editor uses only the plain text supplied by that paste event. A paste with no readable text leaves your selection intact.

Image export: only after the user clicks Download, the plugin requests a versioned static resource ZIP from GitHub Releases (including its download CDN). GitHub receives normal request metadata such as the IP address. No notes, license codes, or device request codes are sent. The package contains fonts, images, and credits, not executable code; SHA-256 checks verify the archive and each resource before installation. Files are cached in the vault plugin export-studio directory for offline use. Custom photos and fonts stay in export-photos and export-fonts.

Existing trial timestamps from earlier versions are read from local application IndexedDB to honor their original expiry. Export layout preferences are stored in plugin data.json; the plugin does not keep a second saved copy of the exported note text. Exported files stay in the chosen vault folder.

WeChat article layout runs locally. It reads the selected note or text and referenced local images. Temporary article edits and selected-text colors are discarded when the window closes. Layout preferences, templates, palettes, and explicitly saved endings are stored in plugin data.json. Copy writes article HTML and plain text to the clipboard on request. Export saves HTML, PNG, or ZIP files after preview confirmation. HTML includes embedded local images to the vault attachment location or a user-selected folder within the vault. HTML and clipboard output retain remote image URLs, which may be requested by the renderer or receiving editor. When the user chooses image export, the plugin fetches referenced remote images without credentials to embed them in the PNG. Image hosts receive ordinary request metadata such as IP address. The plugin sends no article text or license data. Cross-origin restrictions or download failures block image export with a message. The plugin does not log in to WeChat, upload articles, or publish them.
