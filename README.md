# Background Image for NotepadCP

Standalone, optional declarative plugin v1.0.0. Not included in the NotepadCP executable.
Requires plugin SDK **2**, introduced with NotepadCP **0.3.7**. SDK 1 hosts do not install it.

Open **Plugins → Plugins Admin… → Install JSON manifest…**, choose `cpnotepad-background-image.json`, review its only permission and confirm. Then go to **Plugins → Background Image → Configure editor background…** to choose a local PNG or JPEG (up to 16 MiB / 16 megapixels). A copy stays in the editor profile; the plugin has no filesystem, network or document access. Adjust opacity (default 15%) or use fit, cover, stretch or tile. Disable to hide, re-enable to restore; remove the image or uninstall to clear its saved copy. Both editor panes use the image; menus, text and selection stay opaque.

Release assets: the installable JSON, its .marketplace.json sidecar and LICENSE. This directory does not publish, tag or register itself.
