# UsedStore – Used Products E-commerce SaaS

UsedStore is a SaaS platform that enables individuals and businesses to create their own online stores, manage used products, track inventory, and sell products through an integrated e-commerce system.

## 🚀 Key Features

- **Store Management:** Create and manage personalized online stores.
- **Product Management:** Add, update, delete, and organize used products.
- **Inventory Management:** Track product stock, availability, and quantities.
- **Image Management:** Upload and manage product images using Cloudinary.
- **Payment Integration:** Support secure online payment processing.
- **Authentication:** Secure user registration and login.
- **Form Validation:** Reliable data validation using Zod and React Hook Form.
- **Responsive Design:** Accessible storefront and dashboard across devices.

## 🛠️ Tech Stack

- **Frontend & Backend:** Next.js 15 (App Router)
- **Language:** TypeScript
- **UI Styling:** Tailwind CSS v4
- **Database:** MongoDB with Mongoose
- **Authentication:** NextAuth.js & bcryptjs
- **Image Storage:** Cloudinary
- **Form Management:** React Hook Form
- **Validation:** Zod

## 🏗️ Architecture

Built with Next.js using a modular architecture, separating store management, product management, inventory, authentication, and payment functionality.

## ⚙️ Getting Started

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd used-store
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env.local` file:

```env
MONGODB_URI=
NEXTAUTH_SECRET=
NEXTAUTH_URL=http://localhost:3000

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

Add your payment provider credentials when configuring payment integration.

### 4. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## 📌 Project Goal

To make online selling easier by providing individuals and businesses with the tools to establish digital stores, manage used products and inventory, and accept online payments.

---

**UsedStore – Create Your Store. Manage Products. Start Selling.**
