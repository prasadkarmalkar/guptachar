# Guptachar

Encrypted secret-sharing web application built with Next.js, TypeScript, Tailwind CSS, and MongoDB (Mongoose).

## Features

- Encrypts secrets with AES-128-CBC (`crypto`) using a randomly generated key and IV per secret
- Generates shareable links with the decryption key passed via URL query parameter (`?secretKey=...`)
- Supports time-based expiration (`expireAfter`) and optional burn-after-reading (`expireOnOpen`)
- Uses Next.js App Router Server Actions for creating, retrieving, and deleting secrets

## Stack

- Next.js 14 (App Router & Server Actions), React 18, TypeScript
- Tailwind CSS
- MongoDB & Mongoose

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.
