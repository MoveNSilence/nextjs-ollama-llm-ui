# nextjs-ollama-llm-ui

Chat with Ollama models in a browser without a separate database. Run Ollama locally, choose a model, and keep your chat history in the browser. Once the required models and dependencies are downloaded, you can chat offline.

## Features

- Save and reopen chats with browser localStorage.
- Pull, delete, and switch Ollama models from the interface.
- Read syntax-highlighted code blocks and copy them with one click.
- Send images to models that support vision and regenerate responses.
- Switch between light and dark themes on desktop or mobile screens.

## Installation

Install [Ollama](https://ollama.com/download) and Node.js 18 or later with npm. Make sure Ollama is running; if it is not already running as a service, start it in a separate terminal:

```sh
ollama serve
```

Download a model to use for your first chat:

```sh
ollama pull gemma
```

From the project root, copy the environment template and install dependencies:

```sh
cp .example.env .env
npm install
```

The default Ollama address in `.env` is:

```dotenv
OLLAMA_URL="http://localhost:11434"
```

Change this value if Ollama runs on another host or port. The address must be reachable from the web application's runtime.

## Usage

Start the Next.js development server on a specific address and port:

```sh
npm run dev -- --hostname 127.0.0.1 --port 3000
```

Open [http://127.0.0.1:3000](http://127.0.0.1:3000), select your downloaded model, and send a message. Use the model controls to pull another model or remove one you no longer need.

**Chat history stays in this browser.** Clearing site data removes locally stored chats; opening the interface in another browser does not transfer them.

If you access the interface through a non-local origin, configure Ollama's `OLLAMA_ORIGINS` to allow that frontend URL, then restart Ollama. See the [Ollama FAQ](https://github.com/ollama/ollama/blob/main/docs/faq.md#how-do-i-configure-ollama-server) for configuration details.

## License

MIT. This project is based on [jakobhoeg/nextjs-ollama-llm-ui](https://github.com/jakobhoeg/nextjs-ollama-llm-ui), also licensed under MIT. Retain the original copyright and permission notice in the LICENSE file when redistributing the code.
