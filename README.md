const express = require("express");
const fs = require("fs");
const app = express();
const PORT = 3000;

app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// File database sederhana
const DB_FILE = "aspirasi.json";

// Load data
function loadAspirasi() {
    if (!fs.existsSync(DB_FILE)) return [];
    return JSON.parse(fs.readFileSync(DB_FILE));
}

// Save data
function saveAspirasi(data) {
    fs.writeFileSync(DB_FILE, JSON.stringify(data, null, 2));
}

// Endpoint kirim aspirasi
app.post("/kirim", (req, res) => {
    const { nama, kelas, isi } = req.body;

    const data = loadAspirasi();
    data.push({
        nama,
        kelas,
        isi,
        waktu: new Date().toISOString()
    });

    saveAspirasi(data);

    res.send("Aspirasi berhasil dikirim!");
});

// Endpoint lihat aspirasi (khusus admin)
app.get("/admin", (req, res) => {
    const password = req.query.password;

    if (password !== "adminOSIS123") {
        return res.status(403).send("Akses ditolak. Password salah.");
    }

    const data = loadAspirasi();
    res.json(data);
});

app.listen(PORT, () => {
    console.log(`Server berjalan di http://localhost:${PORT}`);
});
