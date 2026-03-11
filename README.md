# Render Blueprint test – fork simulation

This repo is a **copy** of [aculich/render-blueprint-test](https://github.com/aculich/render-blueprint-test), used to test whether deploying from a "fork" (a separate repo with the same `render.yaml`) causes Render to fail to find the file.

- Same content: `render.yaml` at repo root (one static site).
- Public repo. **Deploy button below points at this repo**, not the original.

## Deploy from this repo (fork test)

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/aculich/render-blueprint-test-fork/tree/main)

When the Blueprint form loads, check **Blueprint Path**. If it is empty or shows "render.yaml not found", then deploying from a non-original repo (fork/copy) may be the trigger. If Render finds the file, type `render.yaml` if needed and continue.

## Original test repo

- [aculich/render-blueprint-test](https://github.com/aculich/render-blueprint-test) – minimal repo where Render **did** find `render.yaml` (after typing the path).
