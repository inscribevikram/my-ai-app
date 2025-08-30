// Use the older 'require' syntax instead of 'import' for compatibility
const fetch = (...args) => import('node-fetch').then(({default: fetch}) => fetch(...args));

module.exports = async (req, res) => {
  // Check if the request is a POST request
  if (req.method !== 'POST') {
    return res.status(405).json({ error: 'Only POST requests allowed' });
  }

  const { input } = req.body;

  if (!input) {
    return res.status(400).json({ error: 'Input text is required' });
  }

  const prompt = `Generate a professional and enticing real estate listing description for the following property: ${input}`;
  const HF_API_KEY = process.env.HF_API_KEY;
  const HF_API_URL = "https://api-inference.huggingface.co/models/google/flan-t5-base";

  try {
    const hfResponse = await fetch(HF_API_URL, {
        method: 'POST',
        headers: {
            'Authorization': `Bearer ${HF_API_KEY}`,
            'Content-Type': 'application/json'
        },
        body: JSON.stringify({ inputs: prompt })
    });

    if (!hfResponse.ok) {
        const error = await hfResponse.text();
        console.error('Hugging Face error:', error);
        throw new Error(`AI API error: ${hfResponse.status}`);
    }

    const data = await hfResponse.json();
    const generatedText = data[0]?.generated_text || "No text was generated.";

    // Send the success response
    res.status(200).json({ output: generatedText });

  } catch (error) {
    console.error("Server Error:", error);
    res.status(500).json({ error: "Internal server error. Check the logs." });
  }
};
