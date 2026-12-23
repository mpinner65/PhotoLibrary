# PhotoLibrary

A small macOS app for searching a photo archive stored in nested folders.

## Open and run

1. Open `PhotoLibrary.xcodeproj` in Xcode.
2. Select the **PhotoFinder** scheme and run it on **My Mac**.
3. Choose the top-level folder that contains your 11 folders. PhotoFinder scans every nested folder.
4. Search filenames, folder names, file types, camera models, or lens metadata. Double-click a result or use **Open Original** to open the source file.

The app indexes locally and keeps a bookmark to the selected folder so it can rescan next time. Supported formats include common image formats and camera RAW formats. Search is currently based on file and folder names plus embedded camera/lens metadata; it does not yet identify bird species from image pixels.
