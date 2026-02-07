# AI Design Prompt for FidelTele Redesign

Copy and paste the text below into your AI design tool (e.g., Google Stitch, v0.dev, Galileo AI, etc.) to generate a modern Material 3 UI for your app.

---

**Prompt Start:**

> **Role:** You are an expert Flutter UI/UX designer specializing in modern Material 3 design systems.
>
> **Project:** "FidelTele" - A high-end network dashboard and package tracker for Ethiopian mobile users (Ethio telecom and Safaricom Ethiopia).
>
> **Task:** Design a modern, visually stunning Material 3 mobile application for tracking data, voice, and SMS packages. The UI must prioritize "Data Visualization" and "User Clarity."
>
> **Context:** The app parses SMS messages from network providers to display active plans. It supports Ethio telecom (USSD: *804#) and Safaricom Ethiopia (USSD: *704#).
>
> **Design Requirements:**
> 1. **Modern Material 3 Aesthetic**:
>    - Use a clean, spacious layout with large typography (Google Sans/Roboto).
>    - Implement a dynamic color palette: use deep blues and vibrant greens reflecting the provider brands (Ethio & Safaricom).
>    - Use rounded cards (24dp+), subtle shadows, and Material 3 "Surface" containers.
>
> 2. **Advanced Data Visualization**:
>    - **Hero Summary Card**: A gradient-styled container showing "Total Data Remaining" with a large circular progress indicator or a modern wave-fill animation.
>    - **Resource Tiles**: Compact, elegant tiles for "Total Minutes" and "Total SMS" with secondary progress bars.
>    - **Active Plan Cards**: Individual cards for each plan (e.g., "Monthly 10GB", "Night Voice"). Include:
>        - A linear progress bar showing consumption.
>        - A "Time Remaining" chip that turns red when <24 hours left.
>        - Iconography for Data (Globe/Signal), Minutes (Phone), and SMS (Message).
>
> 3. **Core Screens to Design**:
>    - **Dashboard**: The main hub. Features the Hero Summary, Quick Actions (Floating Action Button for USSD Refresh), and the filterable list of Active Plans.
>    - **Provider View**: A screen that breaks down usage by "Ethio telecom" and "Safaricom," showing which SIM is consuming more resources.
>    - **Message Inbox**: A clean, parsed view of incoming balance SMS. Use status badges like "Successfully Parsed" or "Update Available."
>    - **Onboarding**: A high-fidelity welcome flow with 3 steps: "Welcome," "Automatic Tracking (SMS Permission)," and "Stay Notified."
>
> 4. **User Interactions**:
>    - Design for "Pull to Refresh" to update balance via USSD.
>    - Visual feedback for empty states (e.g., an "empty inbox" illustration).
>    - "Expiring Soon" alerts that pop out with high-contrast Material 3 "Error" or "Tertiary" colors.
>
> 5. **Target Audience**: Ethiopian users. The design should feel premium, accessible, and optimized for both light and dark modes.
>
> **Deliverable:** Generate a high-fidelity UI design concept. If possible, provide the Flutter code for the Dashboard and Plan Card components using Material 3 widgets.

**Prompt End**

---

### Tips for best results:
* **Add Screenshots:** If the tool supports it, upload screenshots of your current app along with this prompt.
* **Specify Code:** If you want actual Flutter code, add "Provide the complete Flutter code using the latest Material 3 widgets" to the end of the prompt.
* **Iterate:** If the first result isn't perfect, ask the AI to "Make the cards more minimal" or "Use more vibrant gradients for the summary section."
