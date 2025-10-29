# Shoes-Store
Built with Next.js 15.2.4 and TypeScript, it features an accessible, responsive UI powered by Shadcn/ui and styled using Tailwind CSS. React Hook Form/Zod ensures robust form handling, complemented by Recharts for potential analytics and next-themes for dark mode support.

# Project-Shoes-Store-HN

A high-performance, modern e-commerce platform for a shoes store, built to provide a fast and accessible shopping experience.

## 🌟 Features

* **Modern Storefront:** Built with **Next.js 15.2.4** and the App Router for optimal performance and SEO.
* **Accessible UI:** Components are based on **Shadcn/ui** and **Radix UI** primitives, ensuring high accessibility standards.
* **Responsive Design:** Utilizes **Tailwind CSS** for a utility-first approach that ensures the layout looks great on any device.
* **Product Listings:** Supports dynamic routing for detailed product pages.
* **Form Validation:** Robust user input handling for checkout and sign-up/login using **React Hook Form** and **Zod**.
* **Theming:** Integrated Dark Mode support via `next-themes`.
* **Analytics Ready:** Includes **Recharts** for potential integration with a sales dashboard or admin panel.

## ⚙️ Installation and Setup

### Prerequisites

* Node.js (LTS version recommended)
* npm or yarn

### Steps

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/project-shoes-store-hn.git](https://github.com/your-username/project-shoes-store-hn.git)
    cd project-shoes-store-hn
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    # or
    yarn install
    ```

3.  **Run the development server:**
    ```bash
    npm run dev
    # or
    yarn dev
    ```
    The application will be available at [http://localhost:3000](http://localhost:3000).

## 📦 Core Dependencies

This project is configured with a comprehensive UI and development stack:

| Area | Package(s) | Role |
| :--- | :--- | :--- |
| **Framework** | `next`, `react`, `react-dom` | Core React framework. |
| **UI/Accessibility**| `@radix-ui/*`, `vaul` | Headless, accessible components. |
| **Styling** | `tailwindcss`, `class-variance-authority` | Utility-first styling. |
| **Forms/Validation**| `react-hook-form`, `zod` | Efficient form management and schema validation. |
| **Data/Chart** | `recharts` | Used for data visualization (e.g., sales trends). |
| **Icons** | `lucide-react` | Modern, consistent icon set. |

## 📐 Configuration Details

Your project is set up with specific configuration for component loading:

| Config File | Setting | Value |
| :--- | :--- | :--- |
| `components.json` | Component Alias | `@/components/ui` |
| `components.json` | Utility Alias | `@/lib/utils` |
| `tailwind.config.ts` | Dark Mode | `class` |
| `next.config.mjs` | ESLint/TypeScript | Ignored during builds |

## 📄 License

This project is licensed under the [LICENSE NAME HERE] License - see the `LICENSE` file for details.
