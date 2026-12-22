# generator-only

The document generators from BizzFlow, copied out with their original paths so they can be added to another Next.js project. This is a set of source files, not a project: there is no `package.json` and it does not build on its own.

## What is here

| Path | Contents |
| --- | --- |
| `src/lib/bill-generator/` | The PDF generators and their shared helpers |
| `bill_generator/template/` | PDF templates the generators load at run time |
| `bill_generator/fonts/` | Fonts embedded by the TIME invoice and Allo bill |
| `assets/tenancy-agreement-template.pdf` | Template for the tenancy agreement |
| `src/components/dashboard/ChatImageGenerator.tsx` | The Conversation Chat (WhatsApp-style closing script), rendered in the browser and captured as a PNG |
| `src/lib/chat-script.ts` | Builds the chat's text |
| `src/components/order-entry/GenerateDocRunner.tsx` | Order Entry runner: generates a document and attaches it |
| `src/components/dashboard/MergePdfDialog.tsx` | Per-case "combine into one PDF" dialog |
| `src/lib/order-documents.ts` | The document card definitions: label, required fields, filename slug |
| `src/app/api/orders/generate-document/` | One route that serves every generator from plain form values. The best reference for how to call them |
| `src/app/api/orders/combine-documents/` | Combines an order's documents into one PDF |
| `src/app/api/bills/` | The Case List routes, one per document type. These read `wifibizz_cases` |
| `src/lib/__tests__/` and other `__tests__/` | Vitest tests for the above |
| `src/components/ui/`, `src/components/arc/`, `src/components/design/` | The modal, button, input and design-switch files the components import |

## Generators

| Document | File | Entry point |
| --- | --- | --- |
| Conversation Chat | `src/components/dashboard/ChatImageGenerator.tsx` | `WhatsAppChat` |
| Umobile Bill | `src/lib/bill-generator/umobile-modem.ts` | `buildInternetBillPdf` |
| Utility Bill | `src/lib/bill-generator/utility-bill.ts` | `generateUtilityBill` |
| Borneo electric bills (SESB, SESCO) | `src/lib/bill-generator/borneo-electric-bill.ts` | |
| TA (tenancy agreement) | `src/lib/bill-generator/tenancy-agreement.ts` | `generateTenancyAgreement` |
| Auth Letter | `src/lib/bill-generator/authorization-letter.ts` | `generateAuthorizationLetter` |
| Biz Auth Letter | `src/lib/bill-generator/biz-authorization-letter.ts` | `generateBizAuthorizationLetter` |
| TIME Invoice | `src/lib/bill-generator/time-invoice.ts` | `generateTimeInvoice` |
| Maxis Bill | `src/lib/bill-generator/maxis-bill.ts` | `generateMaxisBill` |
| Allo Bill | `src/lib/bill-generator/allo-bill.ts` | `generateAlloBill` |

## Things to know when adding this to another project

**Template paths.** The generators read templates and fonts with `path.join(process.cwd(), 'bill_generator', ...)` and `assets/tenancy-agreement-template.pdf`. Keep those folders at the project root, or change the paths.

**Import alias.** Imports use `@/` for `src/`.

**Files that were not copied.** These are imported by the copied files but belong to BizzFlow's database, login and storage. Provide your own versions or remove the calls:

- `src/lib/prisma.ts` and `src/generated/prisma/`
- `src/lib/r2.ts` (Cloudflare R2 storage)
- `src/auth.ts`
- `src/actions/order.ts` (`uploadOrderDocument`, used by `GenerateDocRunner`)
- `src/actions/plans.ts`, `src/actions/plan-details.ts` (fee lookup, used by `monthly-fee-prompt.tsx`)
- `src/lib/case-limit.ts`
- `src/lib/crawler/` (used by the `api/bills` routes)

**Images stored outside the code.** Two generators load images from the database and R2, so none are in this repo:

- `landlord-signature.ts` reads the `LandlordSignatureImage` table (`landlord_signature_images`: `id`, `r2_key`, `filename`, `content_type`, `created_at`).
- `umobile-modem.ts` reads the `UmobileModemImage` table (`umobile_modem_images`, same columns).

**npm packages used.**

```
pdf-lib  @pdf-lib/fontkit  sharp  html-to-image  archiver  zod
@radix-ui/react-dialog  @radix-ui/react-checkbox  @base-ui/react
lucide-react  motion  sonner  class-variance-authority  clsx  tailwind-merge
```

`@neondatabase/serverless` is imported only by the `api/bills` routes.
