# 🧪 LLM Playground: Fine-Tuning-Like Behavior

A beginner-friendly interactive playground that demonstrates how Large Language Models (LLMs) can exhibit "fine-tuned" behavior through **instruction engineering** and **inference parameter tuning** — without actually training the model.

## 🎯 What This Project Does

This web-based playground allows you to:

- **Explore Inference Controls** — Interactively adjust temperature, top-p, and top-k parameters
- **Test System Prompts** — Craft different instructions to shape model behavior
- **Compare Model Outputs** — See how changes affect responses in real-time
- **Learn by Experimentation** — Understand the relationship between settings and output quality

Perfect for understanding how modern LLMs work and how engineers optimize them without retraining.

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- An API key for a Gemini-style LLM API

### Setup

1. **Open the Playground**
   - Open `index.html` in your web browser
   - Or serve it locally with a simple HTTP server:
     ```bash
     python -m http.server 8000
     ```
   - Then navigate to `http://localhost:8000`

2. **Add Your API Key**
   - Paste your API key in the "API Key Setup" section
   - Your key is kept only in the browser tab (not stored or sent anywhere except to the API)

3. **Start Experimenting**
   - Adjust system prompts and inference parameters
   - Submit queries to see how the model responds
   - Try different preset configurations to learn patterns

## 🎮 Features

- **API Key Management** — Secure local storage of credentials
- **System Prompt Editor** — Customize how the model behaves
- **Inference Parameter Controls**:
  - *Temperature* — Controls randomness (0 = deterministic, 1+ = creative)
  - *Top-P* — Nucleus sampling for diverse outputs
  - *Top-K* — Limits token choices by rank
- **Output Display** — View model responses with metadata
- **Preset Configurations** — Quick-start with common fine-tuning patterns
- **Responsive Design** — Works on desktop and mobile

## 📚 Learning Topics

This playground helps you understand:

- How system prompts guide model behavior
- Temperature's effect on output diversity
- Nucleus sampling (top-p) and truncated sampling (top-k)
- Output formatting and style control
- Real-world prompt engineering techniques

## 🛠️ How It Works

1. **Enter your API key** in the setup section
2. **Craft a system prompt** to define the model's behavior
3. **Adjust inference settings** (temperature, top-p, top-k) for fine-tuning
4. **Submit a prompt** and observe the output
5. **Compare results** across different configurations

## ⚙️ Technology Stack

- **HTML5** — Structure
- **CSS3** — Modern styling with CSS variables
- **Vanilla JavaScript** — Client-side logic
- **Gemini API** — LLM backend (or compatible alternatives)

## 📝 Notes

- **Privacy**: Your API key is never stored or transmitted except when making API calls
- **No Tracking**: This is a local-first application
- **Open Source**: Feel free to modify and extend for learning purposes

## 🔗 API Compatibility

Currently configured for Gemini-style APIs. To use with other providers (OpenAI, Anthropic, etc.), modify the API endpoint and request format in the JavaScript section.

## 💡 Tips for Best Results

- Start with a clear, specific system prompt
- Use lower temperatures (0.3-0.7) for consistent behavior
- Adjust top-p and top-k to balance creativity and coherence
- Test the same prompt multiple times to see variance
- Use presets as starting points for your own configurations

## 📄 License

This is a learning project. Feel free to use, modify, and share for educational purposes.

---

**Happy experimenting!** 🚀 Explore how instructions and parameters shape LLM behavior.
