# IDali

**IDali** is a mobile-based ID photo formatting, editing, and layout my first mobile app.

It helps users prepare ID photos in one application by allowing them to capture or upload a photo, edit it, choose an ID size and paper size, adjust the background, and automatically generate a printable layout.


## Features

* User Registration & Login
* Dashboard
* Profile
* Capture or Upload Photo
* Photo Editing
* Background Adjustment
* ID Photo Size Selection
* Paper Size Selection
* Automatic Layout Generation
* Layout Preview
* Save Layout
* Export / Download
* Layout History
* Offline Local Storage

## How It Works

1. **Login/Register** – User creates an account or logs in.
2. **Dashboard** – User accesses the main features.
3. **Capture/Upload** – User takes a photo or selects one from the device.
4. **Edit** – User prepares the photo using the available editing tools.
5. **ID Size** – User selects the required ID photo size.
6. **Background** – User adjusts or changes the photo background.
7. **Paper Size** – User selects the paper size for the layout.
8. **Generate** – IDali automatically arranges multiple copies of the photo.
9. **Preview** – User checks the generated layout.
10. **Save/Export** – User saves, exports, or downloads the final layout.
11. **History** – Previously created layouts can be accessed again.

## Background removal server

With both providers configured, the server sends the photo to remove.bg first. If that request fails, it sends the same photo to Magic Hour for background removal. This can use API credits. Only use photos you have permission to share with both services.

1. Copy [`server/.env.example`](server/.env.example) to `server/.env`. Set `REMOVE_BG_API_KEY` and `MAGIC_HOUR_API_KEY` there. Create the second key in [Magic Hour API Keys](https://magichour.ai/developer?tab=api-keys). Keep both keys out of `EXPO_PUBLIC_` variables.
2. With Node.js 22.13 or later, run `npm run server` from the project root.
3. To use a hosted server, set `EXPO_PUBLIC_IDALI_API_URL` to its HTTPS base URL. The app adds `/api/remove-background`.





