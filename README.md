const express = require("express");
const OpenAI = require("openai");

const app = express();
const PORT = process.env.PORT || 3000;

app.use(express.json());

app.use((req, res, next) => {
  res.header("Access-Control-Allow-Origin", "*");
  res.header("Access-Control-Allow-Methods", "GET, POST, OPTIONS");
  res.header("Access-Control-Allow-Headers", "Content-Type");

  if (req.method === "OPTIONS") {
    return res.sendStatus(200);
  }

  next();
});

const client = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY
});

app.get("/", (req, res) => {
  res.send("NEXUS AI está funcionando! 💜");
});

app.post("/chat", async (req, res) => {
  try {
    const message = req.body.message;

    if (!message || typeof message !== "string") {
      return res.status(400).json({
        error: "Digite uma mensagem."
      });
    }

    const resposta = await client.chat.completions.create({
      model: "gpt-4o-mini",
      messages: [
        {
          role: "system",
          content: "Você é a NEXUS AI, uma inteligência artificial amigável, inteligente e prestativa. Responda em português."
        },
        {
          role: "user",
          content: message
        }
      ]
    });

    res.json({
      reply: resposta.choices[0].message.content
    });

  } catch (error) {
    console.error("Erro na NEXUS AI:", error.message);

    res.status(500).json({
      error: "Não consegui responder agora. Tente novamente."
    });
  }
});

app.listen(PORT, () => {
  console.log(`NEXUS AI funcionando na porta ${PORT}`);
});
