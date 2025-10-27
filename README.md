# 🦷 DentWise - AI-Powered Dental Consultation Platform

A modern Next.js application that provides AI-powered dental consultations, appointment booking, and patient management.

## ✨ Features

- 🤖 **AI Dental Consultation** - Get instant dental advice powered by Claude AI
- 📅 **Appointment Booking** - Book appointments with verified dentists
- 👨‍⚕️ **Doctor Management** - Browse and select from available dental professionals
- 💳 **Subscription Plans** - Flexible pricing with Clerk authentication
- 📊 **Admin Dashboard** - Manage doctors, appointments, and patients
- 🔐 **Secure Authentication** - Powered by Clerk
- 📱 **Responsive Design** - Works seamlessly on all devices

## 🚀 Tech Stack

- **Framework:** Next.js 15 (App Router)
- **Language:** TypeScript
- **Database:** Prisma ORM
- **Authentication:** Clerk
- **AI:** Claude Sonnet 4.5 (Anthropic)
- **Styling:** Tailwind CSS + shadcn/ui
- **State Management:** TanStack Query (React Query)
- **Forms:** React Hook Form + Zod
- **Date Handling:** date-fns

## 📦 Installation

1. **Clone the repository:**
```bash
git clone https://github.com/yourusername/dentwise.git
cd dentwise
```

2. **Install dependencies:**
```bash
npm install
# or
yarn install
# or
pnpm install
```

3. **Set up environment variables:**

Create a `.env.local` file in the root directory:

```env
# Database
DATABASE_URL="your_database_url"

# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up

# Anthropic AI
ANTHROPIC_API_KEY=sk-ant-...

# App URL
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

4. **Set up the database:**
```bash
npx prisma generate
npx prisma db push
```

5. **Run the development server:**
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the application.

## 📁 Project Structure

```
dentwise/
├── app/                    # Next.js App Router pages
│   ├── appointments/       # Appointment booking page
│   ├── dashboard/          # Admin dashboard
│   ├── chat/              # AI chat consultation
│   └── page.tsx           # Landing page
├── components/            # React components
│   ├── landing/          # Landing page components
│   ├── appointments/     # Appointment components
│   └── ui/              # shadcn/ui components
├── hooks/                # Custom React hooks
│   ├── use-appointment.ts
│   ├── use-doctors.ts
│   └── use-patients.ts
├── lib/                  # Utility functions
│   ├── action/          # Server actions
│   └── utils.ts         # Helper functions
├── prisma/              # Database schema
└── public/              # Static assets
```

## 🔑 Key Features Explained

### AI Consultation
- Real-time chat with Claude AI
- Context-aware dental advice
- Conversation history saved to database

### Appointment System
- 3-step booking process:
  1. Select dentist
  2. Choose date & time
  3. Confirm booking
- View upcoming appointments
- Email notifications

### Admin Dashboard
- Manage doctors (CRUD operations)
- View all appointments
- Patient management
- Analytics overview

## 🛠️ Available Scripts

```bash
npm run dev          # Start development server
npm run build        # Build for production
npm start            # Start production server
npm run lint         # Run ESLint
npx prisma studio    # Open Prisma Studio (database GUI)
```

## 🎨 Customization

### Modify Theme Colors
Edit `app/globals.css`:
```css
:root {
  --primary: 220 90% 56%;
  --secondary: 220 14.3% 95.9%;
  /* ...other colors... */
}
```

### Add New Routes
Create files in `app/` directory following Next.js App Router conventions.

## 📄 Database Schema

Main models:
- **User** - Patient information
- **Doctor** - Dentist profiles
- **Appointment** - Booking records
- **Conversation** - AI chat history

See `prisma/schema.prisma` for full schema.

## 🚢 Deployment

### Deploy on Vercel

1. Push your code to GitHub
2. Import project to [Vercel](https://vercel.com)
3. Add environment variables
4. Deploy

### Other Platforms

The app can be deployed to any platform supporting Next.js:
- Netlify
- Railway
- AWS Amplify
- Digital Ocean

## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org) - React framework
- [Clerk](https://clerk.com) - Authentication
- [Anthropic](https://anthropic.com) - Claude AI
- [shadcn/ui](https://ui.shadcn.com) - UI components
- [Vercel](https://vercel.com) - Deployment platform

## 📞 Support

For support, email support@dentwise.com or open an issue on GitHub.

---

Made with ❤️ by [TanMinhNgo]
