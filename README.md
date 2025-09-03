# Project BPH Sekretaris - Frontend

## 📋 Deskripsi Proyek

Aplikasi web frontend untuk sistem manajemen surat BPH (Badan Pengurus Harian) Sekretaris. Aplikasi ini dibangun menggunakan Next.js 14 dengan React 18 dan Material-UI untuk interface yang modern dan responsif.

## ✨ Fitur Utama

- 🔐 **Sistem Autentikasi** - Login/logout dengan JWT token
- 📧 **Manajemen Surat Masuk** - Input, view, dan tracking surat masuk
- 📤 **Manajemen Surat Keluar** - Pembuatan dan pengelolaan surat keluar
- 📂 **Arsip Surat** - Sistem arsip dengan pencarian dan filter
- 📊 **Dashboard Analytics** - Statistik dan overview data surat
- 🎨 **UI Modern** - Interface yang bersih dengan Material-UI
- 📱 **Responsive Design** - Optimal di desktop, tablet, dan mobile
- 📄 **Export PDF** - Generate dan download surat dalam format PDF
- 📈 **Chart & Visualisasi** - Grafik dan chart untuk data analytics

## 🛠️ Teknologi yang Digunakan

### Core Framework

- **Next.js 14** - React framework dengan App Router
- **React 18** - Library JavaScript untuk UI
- **Material-UI (MUI) 5** - Component library dan theming

### UI & Styling

- **Ant Design** - Additional component library
- **Material Icons** - Icon system
- **React Spring** - Animation library
- **Emotion** - CSS-in-JS styling

### Data & State Management

- **Context API** - State management untuk autentikasi
- **React Hooks** - State dan lifecycle management

### Utilities & Tools

- **Chart.js + React-ChartJS-2** - Data visualization
- **Date-fns & Moment.js** - Date manipulation
- **html2pdf.js & jsPDF** - PDF generation
- **XLSX** - Excel file processing
- **js-cookie** - Cookie management
- **UUID** - Unique identifier generation

### Development Tools

- **ESLint** - Code linting
- **PostCSS** - CSS processing
- **Sharp** - Image optimization

## 📁 Struktur Proyek

```
src/
├── app/                    # Next.js App Router
│   ├── (dashboard)/        # Dashboard layout group
│   │   ├── dashboard/      # Main dashboard page
│   │   ├── suratmasuk/     # Surat masuk management
│   │   ├── suratkeluar/    # Surat keluar management
│   │   └── arsipsurat/     # Arsip surat
│   ├── api/               # API routes
│   ├── login/             # Login page
│   └── globals.css        # Global styles
├── components/            # Reusable components
│   ├── dashboard/         # Dashboard-specific components
│   ├── sidebar/           # Navigation sidebar
│   ├── ui/               # Generic UI components
│   └── SoftBox/          # Custom styled components
├── context/              # React Context providers
├── hooks/                # Custom React hooks
├── services/             # API service functions
├── config/               # Configuration files
└── styles/               # Theme and style utilities
```

## 🚀 Instalasi dan Setup

### Prasyarat

- Node.js 18+
- npm atau yarn
- Git

### Langkah Instalasi

1. **Clone repository**

   ```bash
   git clone [repository-url]
   cd Project-BPH-Sekretaris/Frontend
   ```

2. **Install dependencies**

   ```bash
   npm install
   # atau
   yarn install
   ```

3. **Konfigurasi Environment**

   Update konfigurasi API di `next.config.mjs`:


4. **Jalankan development server**

   ```bash
   npm run dev
   # atau
   yarn dev
   ```

5. **Akses aplikasi**

   Buka browser dan akses: `http://localhost:5800`

## 📝 Available Scripts

```bash
# Development server (port 5800)
npm run dev

# Build aplikasi untuk production
npm run build

# Start production server
npm run start

# Linting code
npm run lint
```

## 🔧 Konfigurasi

### API Configuration

Konfigurasi endpoint API berada di `src/config/api.js`. Update sesuai dengan backend server Anda.

### Theme Customization

Tema aplikasi dapat dikustomisasi di:

- `src/theme.js` - Main theme configuration
- `src/styles/colors.js` - Color palette

### Authentication

Sistem autentikasi menggunakan:

- JWT Token disimpan di localStorage
- Context API untuk state management
- Middleware untuk route protection

## 🔐 Sistem Autentikasi

Aplikasi menggunakan sistem autentikasi berbasis JWT dengan fitur:

- Login dengan email/username dan password
- Auto-redirect setelah login/logout
- Route protection untuk halaman dashboard
- Token refresh handling

## 📊 Fitur Dashboard

- **Stats Cards** - Overview jumlah surat masuk, keluar, dan arsip
- **Charts & Graphs** - Visualisasi data dengan Chart.js
- **Recent Activity** - Activity log terbaru
- **Quick Actions** - Shortcut untuk aksi umum

## 📱 Responsive Design

Aplikasi dioptimalkan untuk berbagai ukuran layar:

- **Desktop** - Full sidebar dan multi-column layout
- **Tablet** - Collapsible sidebar dan adjusted layout
- **Mobile** - Bottom navigation dan single-column layout

## 🎨 Komponen UI

### Custom Components

- `SoftBox` - Flexible container component
- `SoftButton` - Styled button variants
- `SoftCard` - Card component dengan theme
- `SoftTypography` - Typography dengan consistent styling

### Dashboard Components

- `StatsCard` - Kartu statistik dengan icon dan gradient
- `SearchHistory` - Komponen riwayat pencarian
- Custom charts dan visualisasi

## 📄 Export & Reporting

Fitur export tersedia untuk:

- **PDF Generation** - Export surat dan laporan ke PDF
- **Excel Export** - Export data ke format Excel/CSV
- **Print Support** - Print-friendly layouts

## 🔍 Troubleshooting

### Common Issues

1. **Port sudah digunakan**

   ```bash
   # Ganti port di package.json atau kill process
   npx kill-port 5800
   ```

2. **API Connection Error**

   - Periksa konfigurasi NGROK_URL di `next.config.mjs`
   - Pastikan backend server berjalan
   - Cek CORS settings di backend

3. **Build Error**
   ```bash
   # Clear cache dan reinstall
   rm -rf .next node_modules
   npm install
   npm run build
   ```

## 🤝 Contributing

1. Fork repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

## 📞 Support

Jika mengalami masalah atau memiliki pertanyaan:

- Create issue di repository
- Dokumentasi lengkap tersedia di `/docs`
- Hubungi tim development

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.

---

**Built with ❤️ using Next.js and Material-UI**
