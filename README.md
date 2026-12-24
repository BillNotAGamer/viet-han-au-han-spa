# Việt Hàn Âu Hàn Spa

Việt Hàn Âu Hàn Spa is a bilingual digital service platform for a wellness and professional training business. Visitors can explore treatments, compare service details, browse courses and articles, and send a preferred appointment time to reception. Staff manage the catalog, editorial content, and incoming requests in a separate workspace.

![Three stages of the spa platform: explore services and courses, request a preferred appointment time, and follow up in reception](assets/readme/digital-service-experience.webp)

_Conceptual illustration of the customer journey and reception handoff._

## From browsing treatments to contacting reception

A service page needs to answer practical questions about a treatment while giving visitors a clear way to contact the spa. The catalog organizes treatments by category and presents duration and pricing when the service record provides them. Training and journal pages give visitors a separate place to explore courses and articles. The booking form carries the journey into a request for a preferred date and time. Reception can contact the customer, confirm the request, or cancel it through the booking workspace.

## Engineering the catalog and the appointment handoff

### Publish two languages from one service catalog

Duration, pricing, and relationships belong to the service, while copy and page addresses vary by language. The data model separates shared records from translations. Public catalog queries select published services and resolve listings and detail links against the requested locale. Training queries also respect publication time. An untranslated detail page therefore stays out of that language’s catalog.

### Keep incoming requests legible as the catalog changes

A request needs to preserve what the customer saw even if staff later edit the service. The server validates the submission and checks that the selected service is publicly bookable in the current language. It records the requested local date and time and keeps a snapshot of the service name and applicable price information alongside the catalog reference. Reception works from the saved request and manages its status separately. Submitting the form records a preference for staff review.

### Give staff an editorial workflow over related records

A catalog edit can touch translated copy, prices, and media at the same time. Filament resources give staff a separate interface for those records, and dedicated Laravel writers group related changes in database transactions. The service writer maintains price tiers and preserves referenced tiers. The media library tracks where images are in use so staff cannot remove an image still referenced by content.

## Application boundaries

Laravel serves the public site and the Filament staff workspace in one application. Blade renders the localized pages, with Tailwind CSS and Alpine.js supporting the responsive navigation and booking interface. Eloquent connects the public catalog queries, editorial writers, and request workflow to relational storage.

## Evidence and delivery

The public Vietnamese and English homepages, Vietnamese service and training listings, and booking form were accessible through read-only checks. The booking workflow described above is grounded in the [reviewed source](https://github.com/BillNotAGamer/viet-han-au-han-spa/commit/03a0257b4c56cc3d2570355edde03fb7f0a8ac26). Public checks covered page availability. Request submission, staff workflows, and deployment revision parity remain unverified.

## Design and engineering

Billy Tran, Digital Product Engineer, directed the product and engineering work. AI-assisted tools supported research, implementation, testing, and iteration.

[Visit Việt Hàn Âu Hàn Spa](https://viethanauhanspa.com) · [Read the portfolio case study](https://billytran-portfolio.netlify.app/en/work/spa-booking-content-platform) · [Development guide](DEVELOPMENT.md)
