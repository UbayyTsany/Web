#HTML Structure.

Header: Logo portal, judul, dan tombol toggle dark/light mode
Container: Wrapper utama dengan pencarian, filter, dan grid berita
Form Overlay: Modal pop-up untuk tambah/edit berita (hidden by default)
Detail View: Tampilan fullscreen untuk membaca berita lengkap
Footer: Informasi copyright dan deskripsi aplikasi

#CSS Styling

#CSS Variables: Theme system dengan --bg, --text, --card untuk dark/light mode
Grid Layout: Responsive grid untuk kartu berita (min 320px per card)
Modal System: Overlay dengan z-index tinggi untuk form dan detail view
Responsive Design: Flexbox dan grid yang adaptif untuk mobile/desktop
Dark Mode: Class toggle dengan transisi smooth

#JavaScript Functionality
#Data Management

#newsData: Array berisi objek berita dengan id, title, content, author, category, publishDate, image
editingId: Track berita yang sedang diedit

#Core Functions

renderNews(): Filter dan tampilkan berita berdasarkan search/kategori
openForm(): Buka modal untuk tambah/edit berita
saveNews(): Validasi dan simpan data baru/update ke array
deleteNews(): Hapus berita dengan konfirmasi
openDetail(): Tampilan fullscreen dengan navigasi next/prev

#Event Handlers

Search input: Real-time filtering
Category filter: Filter berdasarkan dropdown
Button clicks: Tambah, edit, hapus, view berita
Dark mode toggle: Switch tema dengan localStorage

#Key Features

In-memory storage: Data tersimpan dalam JavaScript array (hilang saat refresh)
Real-time search: Filter langsung tanpa reload
Modal forms: User experience yang smooth dengan overlay
Navigation: Previous/next dalam detail view
Validation: Cek field wajib sebelum save
Responsive: Otomatis adapt untuk berbagai screen size

Aplikasi ini menggunakan vanilla JavaScript tanpa framework, cocok untuk pembelajaran konsep CRUD dan manipulasi DOM dasar.RetryClaude can make mistakes. Please double-check responses.
