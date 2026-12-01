# 🛰️ Delhi Tech Clubs

A directory of tech clubs across Delhi: explore each club on a map and see when it was founded, where it is located and what its flagship event is.

🔗 **Live site:** https://delhitechclubs.aarushoberoi.workers.dev

---

## ✨ Features

- **Interactive map** of tech clubs in Delhi, built with [MapLibre GL JS](https://maplibre.org/)
- **Club profiles** showing:
  - **Founded**: when the club started
  - **Located In**: where in Delhi it is based
  - **Flagship Event**: the club's signature event
- **Club pages** with their own routes, one per club
- **Responsive layout** for desktop and mobile
- **Free to use**, with no sign-up

## 🗂️ Project Structure

```
Delhi-Tech-Clubs/
├── index.html      # Main page
├── dtc.js          # Front-end logic (map, club panels)
├── server.js       # Server entry point
├── routes/         # Server routes
├── views/          # Page templates
├── clubs/          # Club data and pages
├── css/            # Stylesheets
├── img/            # Images and logos
├── public/         # Static files
├── npm:maplibre-gl@4.7.1/   # MapLibre GL (map library)
├── package.json
└── README.md
```

## 🚀 Run Locally

```bash
git clone https://github.com/AarushOberoi/Delhi-Tech-Clubs.git
cd Delhi-Tech-Clubs

npm install
node server.js
```

Then open `http://localhost:3000` (or the port printed in your terminal).

## ☁️ Deployment

Hosted on **Cloudflare Workers**:

```bash
npx wrangler deploy
```

## 🛠️ Built With

- HTML / CSS / JavaScript
- Node.js
- MapLibre GL JS 4.7.1
- Cloudflare Workers (hosting)

## ➕ Adding a Club

1. Add the club's details (name, founded year, location and flagship event) in the `clubs/` folder.
2. Add its logo or image to `img/`.
3. Commit and redeploy.

## 🤝 Contributing

Know a tech club in Delhi that isn't listed? Contributions are welcome:

1. Fork the repository
2. Create a branch: `git checkout -b add/club-name`
3. Commit your changes and open a pull request

## 👤 Author

Made by [Aarush Oberoi](https://github.com/AarushOberoi)
