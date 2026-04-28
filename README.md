# <img src="./public/favicon.svg" alt="Project Logo" width="30" height="30" style="vertical-align: middle; margin-right: 8px;"> GPT Image Playground

A web-based playground to interact with Azure OpenAI's `gpt-image-2` deployment for generating and editing images.

> **Note:** The playground uses `gpt-image-2` through Azure OpenAI keyless authentication. It supports arbitrary resolutions up to 4K with constraint validation.

<p align="center">
  <img src="./readme-images/interface.jpg" alt="Interface" width="600"/>
</p>

## ✨ Features

- **🎨 Image Generation Mode:** Create new images from text prompts.
- **🖌️ Image Editing Mode:** Modify existing images based on text prompts and optional masks.
- **⚙️ Full API Parameter Control:** Access and adjust relevant parameters supported by Azure OpenAI image generation directly through the UI (size, quality, output format, compression, moderation, number of images).
- **📐 Custom Resolutions (gpt-image-2):** Pick from 2K/4K presets or enter an arbitrary Width × Height with live validation against the model's constraints (multiples of 16, max 3840px per edge, ≤ 3:1 aspect ratio, 655,360 to 8,294,400 total pixels).
- **🎭 Integrated Masking Tool:** Easily create or upload masks directly within the editing mode to specify areas for modification. Draw directly on the image to generate a mask.
  <p align="center">
  <img src="./readme-images/mask-creation.jpg" alt="Interface" width="350"/>
  </p>

- **📜 Detailed History & Cost Tracking:**
    - View a comprehensive history of all your image generations and edits.
    - See the parameters used for each request.
    - Get detailed API token usage and estimated cost breakdowns (`$USD`) for each operation. (hint: click the `$` amount on the image)
    - View the full prompt used for each history item.
    - View total historical API cost.
    - Delete items from history

<p align="center">
  <img src="./readme-images/history.jpg" alt="Interface" width="1306"/>
</p>

<p align="center">
  <img src="./readme-images/cost-breakdown.jpg" alt="Interface" width="350"/>
</p>

- **🖼️ Flexible Image Output View:** View generated image batches as a grid or select individual images for a closer look.
- **🚀 Send to Edit:** Quickly send any generated or history image directly to the editing form.
- **📋 Paste to Edit:** Paste images directly from your clipboard into the Edit mode's source image area.
- **💾 Storage:** Supports two modes via `NEXT_PUBLIC_IMAGE_STORAGE_MODE`:
    - **Filesystem (default):** Images saved to `./generated-images` on the server.
    - **IndexedDB:** Images saved directly in the browser's IndexedDB (ideal for serverless deployments).
    - Generation history metadata is always saved in the browser's local storage.

## ▲ Deploy to Vercel

🚨 _CAUTION: If you deploy from `main` or `master` branch, your Vercel deployment will be **publicly available** to anyone who has the URL. Deploying from other branches will require users to be logged into Vercel (on your team) to access the preview build._ 🚨

You can deploy your own instance of this playground to Vercel with one click:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/alasano/gpt-image-1-playground&env=AZURE_OPENAI_ENDPOINT,AZURE_OPENAI_IMAGE_DEPLOYMENT,NEXT_PUBLIC_IMAGE_STORAGE_MODE,APP_PASSWORD&envDescription=Azure%20OpenAI%20endpoint%20and%20gpt-image-2%20deployment%20are%20required.%20Set%20storage%20mode%20to%20indexeddb%20for%20Vercel%20deployments.&project-name=gpt-image-playground&repository-name=gpt-image-playground)

You will be prompted to enter `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_IMAGE_DEPLOYMENT`, and optional `APP_PASSWORD` during deployment setup. For Vercel deployments, it's required to set `NEXT_PUBLIC_IMAGE_STORAGE_MODE` to `indexeddb`.

Azure OpenAI authentication is keyless and uses `DefaultAzureCredential`. Hosted deployments must provide a supported Microsoft Entra credential source, such as workload identity or managed identity, and that identity must have permission to invoke the Azure OpenAI resource.

Note: If `NEXT_PUBLIC_IMAGE_STORAGE_MODE` is not set, the application will automatically detect if it's running on Vercel (using the `VERCEL` or `NEXT_PUBLIC_VERCEL_ENV` environment variables) and default to `indexeddb` mode in that case. Otherwise (e.g., running locally), it defaults to `fs` mode. You can always explicitly set the variable to `fs` or `indexeddb` to override this automatic behavior.

## 🚀 Getting Started [Local Deployment]

Follow these steps to get the playground running locally.

### Prerequisites

- [Node.js](https://nodejs.org/) (Version 20 or later required)
- [npm](https://www.npmjs.com/), [yarn](https://yarnpkg.com/), [pnpm](https://pnpm.io/), or [bun](https://bun.sh/)

### 1. Set Up Azure OpenAI Keyless Auth 🟢

You need an Azure OpenAI resource with a `gpt-image-2` deployment and a Microsoft Entra identity that can access it.

1.  Sign in locally with a credential supported by `DefaultAzureCredential`, such as Azure CLI:

    ```bash
    az login
    ```

2.  Grant your signed-in user or hosted identity an Azure role that can invoke the Azure OpenAI resource, such as **Cognitive Services OpenAI User**.
3.  If you don't have a `.env.local` file, create one.
4.  Add your Azure OpenAI resource endpoint and image deployment name:

    ```dotenv
    AZURE_OPENAI_ENDPOINT=https://your-resource-name.openai.azure.com
    AZURE_OPENAI_IMAGE_DEPLOYMENT=your_gpt_image_2_deployment_name
    # Optional. Set to false to disable sanitized outbound Azure OpenAI HTTP logs.
    AZURE_OPENAI_LOG_OUTBOUND_HTTP=true
    ```

    `AZURE_OPENAI_ENDPOINT` must be the resource root only. Do not include `/openai`, `/deployments`, `/images`, or an `api-version` query string.

    Requests are sent to the Azure OpenAI v1 endpoint at `/openai/v1/images/generations` and `/openai/v1/images/edits`.

    `AZURE_OPENAI_IMAGE_DEPLOYMENT` is sent as the image `model` value. Use the model or deployment name accepted by your Azure OpenAI v1 endpoint; this may differ from the model name `gpt-image-2`.

    Outbound HTTP logging records Azure OpenAI request method, sanitized URL, response status, request ID, and duration. It does not log request bodies or authorization headers.

---

#### 🟡 (Optional) IndexedDB Mode (for serverless hosts) [e.g. Vercel]

For environments where the filesystem is read-only or ephemeral (like Vercel serverless functions), you can configure the application to store generated images directly in the browser's IndexedDB using Dexie.js.

Set the following environment variable in your `.env.local` file or directly in your hosting provider's UI (like Vercel):

```dotenv
NEXT_PUBLIC_IMAGE_STORAGE_MODE=indexeddb
```

When this variable is set to `indexeddb`:

- The server API (`/api/images`) will return the image data as base64 (`b64_json`) instead of saving it to disk.
- The client-side application will decode the base64 data and store the image blob in IndexedDB.
- Images will be served directly from the browser's storage using Blob URLs.

If this variable is **not set** or has any other value, the application defaults to the standard behavior of saving images to the `./generated-images` directory on the server's filesystem.

**Note:** If `NEXT_PUBLIC_IMAGE_STORAGE_MODE` is not set, the application will automatically detect if it's running on Vercel (using the `VERCEL` or `NEXT_PUBLIC_VERCEL_ENV` environment variables) and default to `indexeddb` mode in that case. Otherwise (e.g., running locally), it defaults to `fs` mode. You can always explicitly set the variable to `fs` or `indexeddb` to override this automatic behavior.

#### 🟡 (Optional) Enable Password Validation

```dotenv
APP_PASSWORD=your_password_here
```

When `APP_PASSWORD` is set, the frontend will prompt you for a password to authenticate requests.

<p align="center">
  <img src="./readme-images/password-dialog.jpg" alt="Password Dialog" width="460"/>
</p>

---

### 2. Install Dependencies 🟢

Navigate to the project directory in your terminal and install the necessary packages:

```bash
npm install
# or
# yarn install
# or
# pnpm install
# or
# bun install
```

### 3. Run the Development Server 🟢

Start the Next.js development server:

```bash
npm run dev
# or
# yarn dev
# or
# pnpm dev
# or
# bun dev
```

### 4. Open the Playground 🟢

Open [http://localhost:3000](http://localhost:3000) in your web browser. You should now be able to use the GPT Image Playground!

## 🤝 Contributing

Contributions are welcome! Issues and feature requests, not as much welcome but I'll think about it.

## 📄 License

MIT
