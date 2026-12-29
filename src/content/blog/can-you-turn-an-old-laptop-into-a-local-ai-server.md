---
title: Can You Turn an Old Laptop Into a Local AI Server?
subtitle: My experiment with Ollama, Qwen 3.5 4B and an NVIDIA MX130 with only 2 GB of VRAM
date: 2026-12-29
tags:
  - local-ai
  - ollama
  - open-webui
  - qwen
  - docker
  - ubuntu
  - nvidia
category: tech
description: I ran Qwen 3.5 4B on my old ASUS VivoBook and tested how much a 2 GB NVIDIA MX130 could help. The first result surprised me.
---

I have an old ASUS VivoBook that I no longer use as my main laptop.

While thinking about what to do with it, I kept coming back to one question.

**Can this laptop actually run an AI model?**

Once I saw the first answer in the terminal, I could probably have finished this blog post with a simple **yes**.

But my ASUS also has a dedicated NVIDIA graphics card. So, of course, I wanted to see how much faster it would be if I used it.

In my first test, using only the CPU, I had the whole response in **24.62 seconds**.

When I enabled the NVIDIA GPU and let Ollama decide how to use it, I waited **27.05 seconds** just to see the first bit of text.

This is where the experiment became interesting for me.

## What was I working with?

My laptop is an ASUS VivoBook X510UF.

| Component | What I had |
| --- | --- |
| Processor | Intel Core i5-8250U, 4 cores and 8 threads |
| RAM | 16 GB |
| Integrated graphics | Intel UHD Graphics 620 |
| Dedicated graphics | NVIDIA GeForce MX130 with 2 GB of VRAM |
| Storage | 256 GB M.2 SATA SSD and 480 GB SATA SSD |

The model I decided to try was [Qwen 3.5 4B](https://ollama.com/library/qwen3.5:4b).

The download was around 3.3 GB. The MX130 has only 2 GB of VRAM.

Could the graphics card still help if the whole model could not fit in its memory?

## How I set it up

I installed Ubuntu Server on the ASUS and used Docker Compose to run two containers.

- [Ollama](https://ollama.com/) runs the model and exposes an API.
- [Open WebUI](https://docs.openwebui.com/) gives me a chat interface in the browser.

I downloaded the model from inside the `ollama` service.

```bash
sudo docker compose exec ollama ollama pull qwen3.5:4b
```

If you are wondering why I wrote `ollama` twice, the first one is the name of my Docker Compose service. The second one is the command I run inside the container.

Once I downloaded the model, the ASUS could generate answers locally. With Open WebUI, the idea was to chat from a browser on my Lenovo while the ASUS did all the work.

For the performance tests, I wrote a small Python script to send the same question directly to [Ollama’s API](https://docs.ollama.com/api/generate).

## What did I ask the model?

I gave it a short report to summarize.

> Summarize this home server report in three brief bullets. Include a next step. The family share has 82 GB free. The last successful backup ran nine days ago. Home Assistant is online. No devices are unavailable.

Before anyone asks about the backup, the whole report was just a string in my Python script.

A token can be a word, part of a word or even a punctuation mark. I used a context window of 4,096 tokens, turned off thinking and limited the answer to 96 tokens.

The model picked up on the backup issue. Then I got to the next step.

> Investigate why the backup failed or was skipped in the

And that was it.

I had asked for a next step and then stopped the model in the middle of the sentence with my own 96-token limit.

I wanted to measure three things.

- How long do I wait before I see the first text?
- How long does it take to receive the whole response?
- How many tokens per second does the model generate once it starts answering?

For these first tests, I sent the same prompt twice. The first request included loading the model. For the second request, the model was already in memory and Ollama could reuse some of the work from the first request.

## Was the GPU actually doing anything?

Before I could test the MX130, I had to give the Ollama container access to it. At one point, Docker gave me this error.

```text
could not select device driver "nvidia" with capabilities: [[gpu]]
```

In my setup, I needed the [NVIDIA Container Toolkit](https://docs.ollama.com/docker) and [GPU access in Docker Compose](https://docs.docker.com/compose/how-tos/gpu-support/).

Once that was working, I got the 27.05 seconds I mentioned at the beginning of this post. I decided to repeat the test.

This time I waited **34.52 seconds** for the first text.

I immediately asked the same question again and the first text appeared after **0.35 seconds**.

To check where Ollama had loaded the model, I ran this command on the ASUS.

```bash
sudo docker compose exec ollama ollama ps
```

These were the columns that caught my attention.

```text
NAME          PROCESSOR         CONTEXT
qwen3.5:4b    93%/7% CPU/GPU    4096
```

According to the [PROCESSOR column](https://docs.ollama.com/faq#how-can-i-tell-if-my-model-was-loaded-onto-the-gpu), Ollama had placed 93% of the model in system memory and only 7% in GPU memory.

Then I checked the logs.

```bash
sudo docker compose logs --tail=300 ollama
```

I found these lines.

```text
mtmd_backends: using CUDA0 backend
ggml_backend_cuda_buffer_type_alloc_buffer: allocating 4628.88 MiB on device 0: cudaMalloc failed: out of memory
```

My MX130 has 2,048 MiB of VRAM. A single allocation request was for 4,628.88 MiB.

Qwen 3.5 can also work with images. The `mtmd_backends` line suggested that Ollama was trying to allocate this memory while preparing the image processing component.

**I had only sent a few lines of text.**

## What happens if I choose the number of GPU layers?

One of my favorite settings from this experiment is `num_gpu`.

I set it to `8` on a laptop with exactly one NVIDIA graphics card.

For this model, the value tells Ollama how many layers to move to the GPU. This is also called GPU offloading.

Here is the relevant part of the request I sent to Ollama.

```json
{
  "model": "qwen3.5:4b",
  "think": false,
  "options": {
    "num_ctx": 4096,
    "num_predict": 96,
    "temperature": 0,
    "num_gpu": 8
  }
}
```

I tried 4 layers first. The allocation error no longer appeared in the logs I checked. Then I tried 8 and finally 12.

With 8 layers, I could see both of these lines in the logs.

```text
load_tensors: offloaded 8/33 layers to GPU
mtmd_backends: using CPU backend
```

So, was I using the GPU or the CPU?

Both. The MX130 was running 8 of the 33 layers. The second line was about the image processing component, which Ollama had [kept on the CPU](https://github.com/ollama/ollama/blob/v0.40.26/llm/llama_server.go) when I selected only part of the model for the GPU.

## How much faster was it?

Here are the timings I recorded for the **second request**, with the model already loaded.

| Configuration | First text | Total time | Tokens/s |
| --- | ---: | ---: | ---: |
| CPU only | 0.65 s | 18.19 s | 5.47 |
| Automatic, test 1 | 0.33 s | 16.60 s | 5.90 |
| Automatic, test 2 | 0.35 s | 17.32 s | 5.66 |
| 8 GPU layers | 0.38 s | **14.06 s** | **7.02** |
| 12 GPU layers | 0.38 s | 14.30 s | 6.90 |

With 8 layers, I went from 5.47 to 7.02 tokens per second. That is around **28% more tokens per second** than in my CPU-only test.

For my small report, that meant waiting about **4 seconds less** for the response.

So why did I choose 8 layers when I could fit 12?

With 8 layers, `nvidia-smi` showed 1,319 MiB of GPU memory in use. With 12 layers, it showed 1,593 MiB.

I was using an additional 274 MiB of VRAM and getting almost the same performance. With only one timed repeat for each setting, I would call that a tie and keep the extra memory free.

But what happened to the long wait from the beginning of this post?

With 8 GPU layers, the first text appeared after **10.03 seconds** on the first request. That was quite an improvement over 27 seconds. The CPU alone still got there first, in **7.07 seconds**.

## What about the CPU?

Since a good part of the model was still running on the CPU, I wanted to try one more thing.

Actually, two more things.

First, I tried setting the number of CPU threads manually. I tested 2, 3 and 4 threads. Letting Ollama choose gave me the highest median speed at 6.96 tokens per second.

The second setting was in my Docker Compose file. I had limited how much CPU time the whole container could use.

```yaml
services:
  ollama:
    cpus: 3.0
```

What would happen if I removed the limit completely?

I kept 8 GPU layers and automatic thread selection. For each CPU limit, I sent one request to load the model and then measured three more requests.

| Docker CPU limit | Median tokens/s | Median total time |
| --- | ---: | ---: |
| 3 | 6.80 | 14.44 s |
| 4 | 6.98 | 14.05 s |
| 6 | 6.97 | 14.05 s |
| No limit | 6.98 | 14.05 s |

With a limit of 4 CPUs, the median response time was 14.05 seconds. When I removed the limit completely, I got exactly the same number.

For this laptop, I would keep **8 GPU layers, automatic thread selection and a Docker limit of 4 CPUs**.

## One more surprise in the browser

After all these tests, I opened Open WebUI and got an error saying that my prompt was longer than the available context.

How could a short question be too long?

In Python, I knew exactly what I was sending. In a chat interface, the text I type is only part of the request. The chat history, system prompt and even the descriptions of available tools can also take up space.

I haven't confirmed what caused the error in my case. The first thing I would try is a new chat with the same short prompt. If I still get the error, I would check which [built-in tools](https://docs.openwebui.com/features/tools/built-in-tools/) are enabled for the model.

## Try it on your laptop

If you already have Ollama installed on your laptop, you can start with one command.

```bash
ollama run qwen3.5:4b
```

Once the model is ready, paste the report from earlier in this post and see what it says about my backup.

If you are also curious about the timings, here is a small Python 3 example.

<details>
<summary>Show the Python example</summary>

Run this example on the computer hosting Ollama. It uses the local API on port `11434` and unloads the model before each pair of requests, so try it when the model is idle.

The example tests CPU only, automatic GPU offloading and 8 GPU layers. If you only want to test the CPU, change `(0, None, 8)` to `(0,)`.

```python
import json
import time
from urllib.request import Request, urlopen

url = "http://127.0.0.1:11434/api/generate"
model = "qwen3.5:4b"
prompt = (
    "Summarize this home server report in three brief bullets. Include a next "
    "step. The family share has 82 GB free. The last successful backup ran "
    "nine days ago. Home Assistant is online. No devices are unavailable."
)


def send(**settings):
    body = json.dumps({"model": model, **settings}).encode()
    headers = {"Content-Type": "application/json"}
    return urlopen(Request(url, data=body, headers=headers), timeout=180)


for layers in (0, None, 8):
    with send(keep_alive=0, stream=False) as response:
        response.read()

    options = {"num_ctx": 4096, "num_predict": 96, "temperature": 0}
    if layers is not None:
        options["num_gpu"] = layers

    print("GPU layers", "automatic" if layers is None else layers)
    for run in (1, 2):
        start = time.perf_counter()
        first = None
        with send(prompt=prompt, think=False, stream=True, options=options) as response:
            for line in response:
                if not line.strip():
                    continue
                event = json.loads(line)
                if event.get("error"):
                    raise RuntimeError(event["error"])
                if first is None and event.get("response"):
                    first = time.perf_counter() - start
                if event.get("done"):
                    total = time.perf_counter() - start
                    if first is None or not event.get("eval_duration"):
                        raise RuntimeError("Missing text or timing data")
                    speed = event["eval_count"] * 1e9 / event["eval_duration"]
                    print(f"Run {run} | First text {first:.2f} s | "
                          f"Total {total:.2f} s | {speed:.2f} tokens/s")
                    break
            else:
                raise RuntimeError("The response ended before Ollama finished")
```

Ollama returns `eval_count` for the number of generated tokens and `eval_duration` for the time it took to generate them in nanoseconds. That is why I multiply by `1e9` to get tokens per second.

</details>

## Final thoughts

If you have an old laptop and you are wondering whether you need a dedicated graphics card to try this, I got my first answer before I even gave Docker access to the MX130.

And if I had only timed the first response with the GPU enabled, I would probably have turned it off again.

Instead, I ended up reading Docker logs, counting GPU layers and checking how many milliseconds I had to wait for the first word.

All of this was for the same small report about a backup that never existed.

Of course, these are my results with one laptop, one model and one short prompt.

But now, if you ask me how fast my old laptop can answer a question, I will have a question for you.

**Is it the first question or the second one?**
