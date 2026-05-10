import Anthropic from "@anthropic-ai/sdk";

export const config = { api: { bodyParser: { sizeLimit: "10mb" } } };

export default async function handler(req, res) {
  if (req.method !== "POST") return res.status(405).end();

  try {
    const { pdfBase64, filename } = req.body;

    // Decode PDF and extract text
    const pdfBuffer = Buffer.from(pdfBase64, "base64");
    const pdfParse = require("pdf-parse");
    let text = "";
    try {
      const data = await pdfParse(pdfBuffer);
      text = data.text;
    } catch (e) {
      text = "";
    }

    if (!text || text.trim().length < 20) {
      return res.status(400).json({ error: "לא ניתן לקרוא את הקובץ. נסה CSV." });
    }

    const client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });

    const response = await client.messages.create({
      model: "claude-opus-4-5",
      max_tokens: 4000,
      messages: [
        {
          role: "user",
          content: `נתח את קובץ העו"ש הבנקאי הישראלי הבא וחלץ את כל העסקאות.
החזר JSON בלבד, ללא הסברים, ללא markdown:
{"income":[{"label":"שם","amount":1000,"cat":"קטגוריה"}],"expense":[{"label":"שם","amount":500,"cat":"קטגוריה"}]}

קטגוריות הכנסה: משכורת | עצמאי/ייעוץ | הפקדת שיק | השקעות | החזרים | העברה נכנסת | הכנסה אחרת
קטגוריות הוצאה: כרטיס אשראי | משכנתא/הלוואה | ביטוח ופנסיה | תקשורת | חשמל ומים | סופר/קניות | בריאות | צדקה | העברה יוצאת | אחר

כללים: סכומים חיוביים בלבד. עמודת זיכוי/זכות = הכנסה. עמודת חיוב/חובה = הוצאה. התעלם משורות יתרה וסיכום.

טקסט הקובץ (${filename}):
${text.slice(0, 8000)}`,
        },
      ],
    });

    const raw = response.content[0].text;
    const match = raw.match(/\{[\s\S]*\}/);
    if (!match) throw new Error("AI לא החזיר JSON תקין");

    const parsed = JSON.parse(match[0]);
    const income = (parsed.income || []).filter((x) => x?.amount > 0).map((x) => ({ ...x, amount: Number(x.amount) }));
    const expense = (parsed.expense || []).filter((x) => x?.amount > 0).map((x) => ({ ...x, amount: Number(x.amount) }));

    return res.status(200).json({ income, expense });
  } catch (e) {
    console.error(e);
    return res.status(500).json({ error: e.message });
  }
}
