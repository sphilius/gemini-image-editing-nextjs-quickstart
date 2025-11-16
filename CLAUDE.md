# CLAUDE.md - AI Assistant Guide

## Project Overview

This is a **Next.js 15 application** that provides image generation and editing capabilities using **Google Gemini 2.0 Flash**. The application allows users to:
- Generate images from text prompts
- Edit existing images using natural language instructions
- Maintain conversation context for iterative refinements
- Download generated/edited images

**Tech Stack:**
- **Framework:** Next.js 15.2.4 (React 19, App Router)
- **Language:** TypeScript 5
- **AI Model:** Google Gemini 2.0 Flash (`gemini-2.0-flash-exp-image-generation`)
- **AI SDK:** `@google/genai` v0.6.0
- **UI Library:** shadcn/ui (Radix UI primitives + Tailwind CSS)
- **Styling:** Tailwind CSS 3.4.1 with custom theming
- **Icons:** lucide-react
- **Themes:** next-themes with dark/light mode support

---

## Project Structure

```
/
├── app/                          # Next.js App Router
│   ├── api/
│   │   └── image/
│   │       └── route.ts          # API endpoint for image generation/editing
│   ├── layout.tsx                # Root layout with theme provider
│   ├── page.tsx                  # Main page (image editor UI)
│   └── globals.css               # Global styles and Tailwind directives
├── components/                   # React components
│   ├── ui/                       # shadcn/ui components
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── input.tsx
│   │   ├── sheet.tsx
│   │   ├── popover.tsx
│   │   └── textarea.tsx
│   ├── ImagePromptInput.tsx      # Prompt input component
│   ├── ImageUpload.tsx           # Image upload/drag-drop component
│   ├── ImageResultDisplay.tsx    # Display generated image + history
│   └── providers.tsx             # Theme provider wrapper
├── lib/                          # Utilities and types
│   ├── types.ts                  # TypeScript interfaces
│   └── utils.ts                  # Utility functions (cn, etc.)
├── public/                       # Static assets
├── .env.example                  # Environment variable template
├── Dockerfile                    # Docker containerization config
├── package.json                  # Dependencies and scripts
├── tsconfig.json                 # TypeScript configuration
├── tailwind.config.ts            # Tailwind CSS configuration
├── eslint.config.mjs             # ESLint configuration
└── next.config.ts                # Next.js configuration
```

---

## Key Files and Their Responsibilities

### `/app/page.tsx` (Main UI)
- **Client component** (`"use client"`)
- Manages application state:
  - `image`: Uploaded image (base64 data URL)
  - `generatedImage`: Latest generated/edited image
  - `description`: AI-generated text description
  - `loading`: Loading state
  - `error`: Error messages
  - `history`: Conversation history with AI
- Workflow:
  1. User uploads image (optional) or provides prompt
  2. Sends request to `/api/image` endpoint
  3. Displays generated image
  4. Allows iterative editing with conversation context

### `/app/api/image/route.ts` (API Endpoint)
- **POST endpoint** for image generation/editing
- **Request payload:**
  ```json
  {
    "prompt": "string (required)",
    "image": "data:image/png;base64,... (optional)",
    "history": [HistoryItem] (optional)
  }
  ```
- **Response payload:**
  ```json
  {
    "success": true,
    "image": "data:image/png;base64,...",
    "description": "string or null"
  }
  ```
- **Key logic:**
  1. Validates `GEMINI_API_KEY` environment variable
  2. Validates request data (prompt required, image format validation)
  3. Converts conversation history to Gemini API format
  4. Calls Gemini 2.0 Flash with `responseModalities: ["Text", "Image"]`
  5. Extracts text and image from response
  6. Returns base64 image + description

### `/lib/types.ts` (Type Definitions)
```typescript
interface HistoryItem {
  role: "user" | "model";
  parts: HistoryPart[];
}

interface HistoryPart {
  text?: string;
  image?: string; // data:image/png;base64,...
}
```

### `/components/ImageUpload.tsx`
- Uses `react-dropzone` for drag-and-drop file upload
- Accepts PNG, JPG, JPEG, WEBP formats
- Converts uploaded images to base64 data URLs
- Max file size: 10MB (default dropzone limit)

### `/components/ImagePromptInput.tsx`
- Input field for text prompts
- Conditional placeholder text (generation vs editing mode)
- Submit button with loading state

### `/components/ImageResultDisplay.tsx`
- Displays generated image
- Shows conversation history in a side sheet/popover
- Reset button to clear state
- Download functionality for images

---

## Development Workflows

### Local Development Setup

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Set up environment variables:**
   ```bash
   cp .env.example .env
   ```
   Then add your Gemini API key:
   ```env
   GEMINI_API_KEY=your_gemini_api_key
   ```
   Get your API key from: https://ai.google.dev/gemini-api/docs/api-key

3. **Run development server:**
   ```bash
   npm run dev
   # Uses Next.js Turbopack for faster builds
   ```
   Access at: http://localhost:3000

4. **Run linting:**
   ```bash
   npm run lint
   ```

5. **Build for production:**
   ```bash
   npm run build
   npm run start
   ```

### Docker Development

1. **Build image:**
   ```bash
   docker build -t nextjs-gemini-image-editing .
   ```

2. **Run container:**
   ```bash
   docker run -p 3000:3000 -e GEMINI_API_KEY=your_key nextjs-gemini-image-editing
   # OR with .env file:
   docker run -p 3000:3000 --env-file .env nextjs-gemini-image-editing
   ```

### Deployment

- **Vercel:** One-click deployment button available in README
- **Docker:** Multi-stage Dockerfile optimized for production
- **Environment variables:** `GEMINI_API_KEY` must be set in deployment environment

---

## Code Conventions and Patterns

### TypeScript
- **Strict mode:** Disabled (`"strict": false` in tsconfig.json)
- **Target:** ES2017
- **Module resolution:** Bundler (Next.js 15)
- **Path aliases:** `@/*` maps to project root

### React Patterns
1. **Client components:** Use `"use client"` directive for interactive components
2. **Server components:** Default for app directory (e.g., layout.tsx)
3. **State management:** React hooks (`useState`) - no external state library
4. **Form handling:** Controlled inputs with `onChange` handlers

### Component Structure
- **Props interfaces:** Define TypeScript interfaces for component props
- **File naming:** PascalCase for components (e.g., `ImageUpload.tsx`)
- **Export pattern:** Named exports for utilities, default exports for pages/components

### Styling
- **Tailwind CSS:** Utility-first approach
- **Theme variables:** CSS custom properties in `globals.css`
- **Dark mode:** Class-based strategy with `next-themes`
- **Component variants:** Use `class-variance-authority` (CVA) for variant handling
- **Utility function:** `cn()` from `lib/utils.ts` merges Tailwind classes

### API Routes
- **Pattern:** Route handlers in `route.ts` files
- **Error handling:** Try-catch blocks with detailed error responses
- **Logging:** Console.log for debugging (consider structured logging for production)
- **Validation:** Explicit input validation with error messages

### Environment Variables
- **Access:** Use `process.env.VARIABLE_NAME`
- **Required variables:** `GEMINI_API_KEY`
- **Best practice:** Always provide `.env.example` for documentation

---

## AI Integration Details

### Gemini API Configuration
```typescript
const ai = new GoogleGenAI({ apiKey: GEMINI_API_KEY });
const MODEL_ID = "gemini-2.0-flash-exp-image-generation";

// Generation config
{
  temperature: 1,
  topP: 0.95,
  topK: 40,
  responseModalities: ["Text", "Image"]
}
```

### Conversation History Format
- **Client-side:** Stored as `HistoryItem[]` with text and base64 data URLs
- **API conversion:** Data URLs split and converted to `inlineData` format:
  ```typescript
  {
    role: "user" | "model",
    parts: [
      { text: "prompt text" },
      { inlineData: { data: "base64...", mimeType: "image/png" } }
    ]
  }
  ```
- **Important:** Only user messages can contain images in history (model responses should contain text + image separately)

### Image Processing
1. **Upload:** File → canvas → base64 data URL
2. **API request:** Data URL → extract base64 + MIME type
3. **API response:** Base64 → reconstruct data URL
4. **Display:** Data URL → `<img src={dataUrl} />`

---

## Common Development Tasks

### Adding a New Component

1. Create component file in `components/` directory:
   ```typescript
   "use client"; // If interactive

   interface MyComponentProps {
     title: string;
     onAction: () => void;
   }

   export function MyComponent({ title, onAction }: MyComponentProps) {
     return (
       <div className="p-4">
         <h2>{title}</h2>
         <button onClick={onAction}>Action</button>
       </div>
     );
   }
   ```

2. Import and use in page:
   ```typescript
   import { MyComponent } from "@/components/MyComponent";
   ```

### Adding a New API Route

1. Create route handler:
   ```typescript
   // app/api/my-route/route.ts
   import { NextRequest, NextResponse } from "next/server";

   export async function POST(req: NextRequest) {
     try {
       const data = await req.json();
       // Process request
       return NextResponse.json({ success: true, data });
     } catch (error) {
       return NextResponse.json(
         { success: false, error: error.message },
         { status: 500 }
       );
     }
   }
   ```

2. Call from client:
   ```typescript
   const response = await fetch("/api/my-route", {
     method: "POST",
     headers: { "Content-Type": "application/json" },
     body: JSON.stringify(data)
   });
   const result = await response.json();
   ```

### Modifying the AI Prompt Behavior

- Edit the prompt construction in `app/api/image/route.ts` (lines 119-157)
- Modify `messageParts` array to include additional context
- Adjust generation config parameters (temperature, topP, topK)

### Adding New UI Theme Colors

1. Edit `app/globals.css`:
   ```css
   @layer base {
     :root {
       --my-color: 210 40% 96.1%;
     }
     .dark {
       --my-color: 222.2 84% 4.9%;
     }
   }
   ```

2. Update `tailwind.config.ts`:
   ```typescript
   colors: {
     myColor: "hsl(var(--my-color))",
   }
   ```

3. Use in components:
   ```tsx
   <div className="bg-myColor text-myColor-foreground">
   ```

---

## Testing Guidelines

### Manual Testing Checklist
- [ ] Image generation from text prompt
- [ ] Image upload and editing
- [ ] Conversation history preservation
- [ ] Iterative refinements (multiple edits)
- [ ] Dark/light theme switching
- [ ] Error handling (invalid API key, network errors)
- [ ] Image download functionality
- [ ] Mobile responsiveness
- [ ] Drag-and-drop file upload

### Error Scenarios to Test
1. Missing `GEMINI_API_KEY`
2. Invalid image format
3. Malformed base64 data
4. Gemini API rate limiting
5. Network failures
6. Large image files (>10MB)

---

## Troubleshooting

### Common Issues

**Issue:** "GEMINI_API_KEY is not configured"
- **Solution:** Ensure `.env` file exists with valid API key

**Issue:** "No image data in Gemini response"
- **Solution:** Check that model supports image generation (use `gemini-2.0-flash-exp-image-generation`)

**Issue:** Base64 decoding errors
- **Solution:** Validate data URL format: `data:image/png;base64,...`

**Issue:** CORS errors in development
- **Solution:** Use Next.js API routes (already implemented) instead of direct client-side calls

**Issue:** Build fails with TypeScript errors
- **Solution:** Run `npm run build` to see specific errors; check `tsconfig.json` settings

---

## Architecture Decisions

### Why App Router over Pages Router?
- Next.js 15 default and recommended approach
- Better streaming and Suspense support
- Simplified data fetching patterns
- React Server Components support

### Why shadcn/ui over other component libraries?
- Copy-paste approach (no package lock-in)
- Built on Radix UI (accessible primitives)
- Full customization with Tailwind CSS
- TypeScript-first design

### Why Client-Side Image Processing?
- Reduces server load
- Faster user feedback
- No need for temporary file storage
- Simplified deployment (stateless API)

### Why Conversation History on Client?
- Reduces API payload size
- Faster subsequent requests
- Better UX (instant history display)
- Simplified state management

---

## Security Considerations

### API Key Management
- **Never commit** `.env` file to version control
- Use environment variables in deployment platforms
- Rotate API keys periodically
- Consider rate limiting for production

### Input Validation
- Validate image format and size before processing
- Sanitize user prompts (avoid injection attacks)
- Implement CSRF protection for production
- Validate base64 encoding

### Image Handling
- Limit file upload sizes (prevent DoS)
- Validate MIME types
- Consider implementing content moderation
- Handle potentially harmful/inappropriate content

---

## Performance Optimization Tips

1. **Image Optimization:**
   - Consider compressing images before upload
   - Use WebP format when possible
   - Implement lazy loading for generated images

2. **API Calls:**
   - Debounce rapid successive requests
   - Implement request cancellation
   - Add retry logic with exponential backoff

3. **Bundle Size:**
   - Tree-shake unused Radix UI components
   - Consider dynamic imports for heavy components
   - Monitor bundle size with Next.js analyzer

4. **Caching:**
   - Cache generated images (localStorage/sessionStorage)
   - Implement service worker for offline support
   - Use Next.js built-in caching strategies

---

## Future Enhancement Ideas

- [ ] Multi-image generation (batch processing)
- [ ] Advanced editing controls (mask-based editing)
- [ ] Image history gallery
- [ ] User authentication and saved sessions
- [ ] Share generated images via URL
- [ ] Export conversation as JSON
- [ ] Implement streaming responses
- [ ] Add image comparison (before/after slider)
- [ ] Support for additional AI models
- [ ] Implement usage analytics

---

## Useful Commands Reference

```bash
# Development
npm run dev              # Start dev server with Turbopack
npm run build            # Build for production
npm run start            # Start production server
npm run lint             # Run ESLint

# Docker
docker build -t app .    # Build Docker image
docker run -p 3000:3000 --env-file .env app  # Run container

# Git (Current Branch)
git status               # Check current branch status
git add .                # Stage changes
git commit -m "message"  # Commit changes
git push -u origin claude/add-claude-documentation-018zJEPB281dRG2RtJSCgRwj
```

---

## Resources and Links

- **Gemini API Docs:** https://ai.google.dev/gemini-api/docs
- **Next.js Documentation:** https://nextjs.org/docs
- **shadcn/ui Components:** https://ui.shadcn.com/
- **Tailwind CSS:** https://tailwindcss.com/docs
- **Radix UI Primitives:** https://www.radix-ui.com/primitives
- **Google GenAI SDK:** https://www.npmjs.com/package/@google/genai
- **Live Demo:** https://huggingface.co/spaces/philschmid/image-generation-editing

---

## Contact and Support

- **Repository:** https://github.com/google-gemini/gemini-image-editing-nextjs-quickstart
- **Issues:** Report bugs via GitHub Issues
- **License:** Apache License 2.0

---

## Notes for AI Assistants

### When Making Changes:
1. Always read existing files before editing
2. Follow established TypeScript patterns
3. Use the existing component structure (shadcn/ui)
4. Test both light and dark themes
5. Maintain backwards compatibility with existing API
6. Update this documentation if making architectural changes

### Code Style Preferences:
- Use functional components with hooks
- Prefer `const` over `let` or `var`
- Use template literals for string interpolation
- Async/await over Promise chains
- Destructure props in function parameters
- Use optional chaining (`?.`) and nullish coalescing (`??`)

### When Adding Features:
1. Check if shadcn/ui has a relevant component first
2. Consider mobile/tablet viewports
3. Add loading states for async operations
4. Implement proper error handling
5. Add TypeScript types/interfaces
6. Consider accessibility (ARIA labels, keyboard navigation)

### Testing Approach:
- Test in both development and production builds
- Verify Docker build works
- Check environment variable handling
- Test error scenarios (API failures, invalid inputs)
- Verify responsive design on multiple screen sizes
