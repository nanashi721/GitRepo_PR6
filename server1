const express = require("express");
const cors = require("cors");

const app = express();
const PORT = process.env.PORT || 10000;

// Дозволяємо запити від клієнтської вебсторінки.
app.use(cors());
app.use(express.json());

// Перевірка доступності сервісу.
app.get("/", (req, res) => {
  res.json({
    service: "Sum Calculator Service",
    status: "running",
    endpoint: "/sum?a=number&b=number"
  });
});

// Обчислення суми двох чисел.
app.get("/sum", (req, res) => {
  const a = Number(req.query.a);
  const b = Number(req.query.b);

  if (req.query.a === undefined || req.query.b === undefined ||
      req.query.a.trim() === "" || req.query.b.trim() === "" ||
      !Number.isFinite(a) || !Number.isFinite(b)) {
    return res.status(400).json({
      error: "Please provide two valid numbers using parameters a and b."
    });
  }

  res.json({ a, b, sum: a + b });
});

app.listen(PORT, "0.0.0.0", () => {
  console.log(`Sum Calculator Service is running on port ${PORT}`);
});
