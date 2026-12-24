# AI Image Editor (server)

![A dog photo before and after its background is removed](docs/cover.jpg)

The server behind a photo editor. You send a picture or a sentence, and it sends back the edited picture.

The cut-out above was made by this project's own background remover, in about 5 seconds.

## The problem

Good photo editing takes skill and expensive software. AI can now do most of it, but every AI service works in its own way: different keys, different formats, different waiting times. A website should not have to deal with all of that, and it should never show those keys to visitors.

## The solution

One server that stands between the website and the AI services. The website asks for a job in simple words, and the server does the rest.

| Job | What it does |
|---|---|
| Remove background | Cuts the subject out of a photo |
| Remove background with a mask | The same, but you paint the part you want to keep |
| Remove objects | Erases what you paint over and fills the gap |
| Outpaint | Extends a photo past its edges |
| Text to image | Draws a picture from a sentence |
| Image to image | Changes a photo to match a sentence |
| Enhance | Makes a small photo bigger and sharper |

It also handles sign-up, login (with Google too), profiles and a credit balance for each user.

## The thinking behind it

- **Background removal runs on our own service first.** It is a small Python app that uses the open U2-Net model, hosted free on [Hugging Face](https://huggingface.co/spaces/pritombiswas9999/rembg-server). A paid service is used only if ours fails, which keeps costs down.
- **Your brush and the AI work together.** When a user paints a mask, the service mixes it with the AI's own guess and then smooths the edge. People know what they want to keep, and the AI is better at fine edges.
- **Unsafe content is stopped first.** Prompts and uploaded pictures are checked before they go to the drawing models. If the check itself fails, the request is refused.
- **Slow jobs do not get lost.** Some pictures take a while to draw. The server gives back a job number, and the website can ask for the result later.

## How it fits together

```
website  ->  this server  ->  our background remover (Hugging Face)
                          ->  ModelsLab (drawing, erasing, extending, enlarging)
                          ->  OpenAI and Clarifai (safety checks)
                          ->  ImageKit (stores the pictures)
                          ->  PostgreSQL (users, credits, usage)
```

## Try the background remover

This part is online and needs no key:

```bash
curl -F "image=@photo.jpg" \
  https://pritombiswas9999-rembg-server.hf.space/api/remove-background-max-bytes \
  -o cutout.png
```

If nobody has used it for a while, the first request takes longer because the service has to wake up.

## Run the server

You need [Node.js](https://nodejs.org) 18 or newer, a PostgreSQL database that accepts SSL, and keys for the services above.

```bash
git clone https://github.com/Pritom2357/Image-Editor-Server.git
cd Image-Editor-Server
npm install
cp .env.example .env   # then fill in your own keys
npm run dev
```

The server starts on port 10000. Open `http://localhost:10000/health` to check it.

## What you can call

| Address | Send |
|---|---|
| `POST /api/remove-background-local` | `image` (our own service) |
| `POST /api/remove-background` | `image` (ModelsLab) |
| `POST /api/remove-background-with-mask` | `image`, `mask` |
| `POST /api/remove-objects` | `mask`, `initImageUrl` |
| `POST /api/outpaint` | `image`, `prompt`, `width`, `height` |
| `POST /api/txt-2-img` | `prompt`, `width`, `height` |
| `POST /api/img-2-img` | `image`, `prompt`, `strength` |
| `POST /api/enhance-image` | `image`, `scale` |
| `POST /api/fetch-queued-image/:id` | Nothing. Gets the result of a slow job |
| `POST /api/users/register`, `/api/users/login` | Account details |
| `GET /auth/google` | Nothing. Starts Google login |

Pictures can be up to 10 MB.

## Limits

- The editing routes do not ask for a login yet. Add that check before you put the server online with your own paid keys.
- The background remover does best when one subject stands out clearly. On a busy or same-coloured background it can cut away too much.

## Made by

[Pritom Biswas](https://github.com/Pritom2357) and [Shuvodip Das](https://github.com/ShuvodipDasSowmik).

Photo by [Matthew Wiebe](https://unsplash.com/photos/U5rMrSI7Pn4) on Unsplash.
