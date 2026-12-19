# Dark theme tokens (shadcn-compatible)

Drop into `src/app/globals.css` inside `@layer base` `:root` / `.dark` as needed. Adjust only project-wide with user consent.

```css
.dark {
  --background: 228 18% 9%;        /* #12141c */
  --foreground: 40 14% 91%;        /* #eceae4 */

  --card: 228 16% 13%;             /* #1a1d28 */
  --card-foreground: 40 14% 91%;

  --popover: 228 16% 13%;
  --popover-foreground: 40 14% 91%;

  --primary: 5 55% 80%;            /* dusty rose #e8b5b1 */
  --primary-foreground: 230 23% 15%;

  --secondary: 260 10% 22%;
  --secondary-foreground: 40 14% 91%;

  --muted: 255 8% 20%;
  --muted-foreground: 255 6% 68%;

  --accent: 260 10% 22%;
  --accent-foreground: 40 14% 91%;

  --destructive: 0 62% 45%;
  --destructive-foreground: 40 14% 91%;

  --border: 228 12% 22%;
  --input: 228 12% 22%;
  --ring: 5 55% 80%;

  --radius: 1rem;
}
```

## Section background utilities (optional)

```css
@layer utilities {
  .bg-band-inset {
    background-color: hsl(228 18% 11%); /* #161922 */
  }
  .bg-hero-wash {
    background-color: hsl(255 12% 19%); /* #2a2838 */
  }
}
```

## Font wiring (Next.js App Router sketch)

```tsx
import { Cormorant_Garamond, DM_Sans } from "next/font/google";

const display = Cormorant_Garamond({
  subsets: ["latin"],
  weight: ["400", "500"],
  variable: "--font-display",
});

const sans = DM_Sans({
  subsets: ["latin"],
  weight: ["300", "400", "500"],
  variable: "--font-sans",
});

// layout.tsx: className={`${display.variable} ${sans.variable} font-sans dark`}
// tailwind.config: fontFamily: { serif: ["var(--font-display)"], sans: ["var(--font-sans)"] }
```