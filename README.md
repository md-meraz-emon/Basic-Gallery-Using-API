# 🖼️ Basic Gallery Using API

A responsive image gallery built with React.js that fetches real images from the [Picsum Photos API](https://picsum.photos/).

---

## 🚀 Features

- Fetches real images from Picsum Photos API
- Pagination with Next & Previous buttons
- Responsive grid layout (2 → 5 columns based on screen size)
- Loading state while images are being fetched
- Click on any image to visit the original source

---

## 🛠️ Technologies Used

- [React.js](https://reactjs.org/)
- [Axios](https://axios-http.com/) — For API calls
- [Tailwind CSS](https://tailwindcss.com/) — For styling
- [Picsum Photos API](https://picsum.photos/) — For random image data

---

## 📁 Project Structure

```
src/
├── components/
│   └── Card.jsx       # Single image card component
└── App.jsx            # Main app with API call & pagination
```

---

## ⚙️ Installation & Setup

**1. Clone the repository**
```bash
git clone https://github.com/md-meraz-emon/Basic-Gallery-Using-API.git
```

**2. Navigate to the project folder**
```bash
cd Basic-Gallery-Using-API
```

**3. Install dependencies**
```bash
npm install
```

**4. Start the development server**
```bash
npm run dev
```

**5. Open in browser**
```
http://localhost:5173
```

---

## 📸 How It Works

- On load, **useEffect** fetches 20 images from the API
- Clicking **Next** loads the next page of images
- Clicking **Prev** goes back to the previous page (disabled on page 1)
- Clicking an image opens the original source in a new tab

---

## 🌐 Live Demo

> Coming soon...
> https://basic-gallery-using-api.vercel.app/

---

## 👨‍💻 Author

**Md. Meraz Emon**  
[GitHub](https://github.com/md-meraz-emon)
