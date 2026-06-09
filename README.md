# Smooth Scrolling in Next.js using Lenis (TypeScript)

## 📌 Concept

This setup enables **smooth, native-like scrolling** in a Next.js application using the **Lenis** library.

Instead of default browser scrolling, Lenis creates a **frame-based scroll animation system** powered by `requestAnimationFrame`.

---

##  Core Working Principle

```txt
User Scroll Input
        ↓
Lenis Engine
        ↓
requestAnimationFrame Loop
        ↓
lenis.raf(time)
        ↓
Smooth Scroll 
```
# Step by step process

## 1. Install Lenis
npm install lenis

## 2. Create the Provider
```tsx
"use client";

import { ReactNode, useEffect } from "react";
import Lenis from "lenis";

interface SmoothScrollProviderProps {
  children: ReactNode;
}

export default function SmoothScrollProvider({
  children,
}: SmoothScrollProviderProps) {
  useEffect(() => {
    const lenis = new Lenis({
      duration: 1.2,
      smoothWheel: true,
      touchMultiplier: 2,
    });

    let animationFrameId: number;

    const raf = (time: number) => {
      lenis.raf(time);
      animationFrameId = requestAnimationFrame(raf);
    };

    animationFrameId = requestAnimationFrame(raf);

    return () => {
      cancelAnimationFrame(animationFrameId);
      lenis.destroy();
    };
  }, []);

  return <>{children}</>;
}
```
## 3. Update Your Root Layout
```tsx
<html lang="en">
      <body>
        <SmoothScrollProvider>{children}</SmoothScrollProvider>
      </body>
    </html>
```

## 4. Add Lenis CSS
Add this to your globals.css.
```tsx
@import "tailwindcss";

html.lenis,
html.lenis body {
  height: auto;
}

.lenis.lenis-smooth {
  scroll-behavior: auto !important;
}

.lenis.lenis-stopped {
  overflow: hidden;
}

.lenis.lenis-scrolling iframe {
  pointer-events: none;
}
```
