![Blnd Kamaran — Machine learning and cybersecurity](./night.gif)

I'm **Blnd Kamaran**, a computer science graduate based in Iraq and a prospective master's student. I'm interested in how machine learning models perform when the data they encounter differs from their training data, especially in network security.

[LinkedIn](https://iq.linkedin.com/in/blnd-kamaran-a83607272) · [Project repositories](https://github.com/b1nd03?tab=repositories)

## Research project

### [CyberSynth IDS](https://github.com/b1nd03/cybersynth-ids) · Synthetic data for intrusion detection

**Does adding synthetic network traffic improve intrusion detection?** I compared a LightGBM classifier trained on real network flows with one trained on a mix of real and synthetic flows. I evaluated both on the same held-out set of real traffic.

The F1 scores were **0.9916** with real data alone and **0.9920** with synthetic data added. The difference was small. A question I'd like to explore next is whether augmentation helps detect rare attack types when the model encounters traffic from a different network.

[Evaluation report](https://github.com/b1nd03/cybersynth-ids/blob/main/outputs/reports/evaluation_report.md) · [Model card and limitations](https://github.com/b1nd03/cybersynth-ids/blob/main/MODEL_CARD.md) · [Dataset documentation](https://github.com/b1nd03/cybersynth-ids/blob/main/dataset_card.md)

## Applied projects

**[LocalAI Writer](https://github.com/b1nd03/LocalAIWriter)** · C#, .NET 8, Ollama<br>
I built a Windows writing assistant that revises selected text using a local language model. It works offline, so users can edit private documents without sending text to a cloud service.

**[AttendAI](https://github.com/b1nd03/AttendAI)** · Python, TypeScript<br>
I built a camera-based attendance application that processes video locally. Administrators can review face samples, verify identity and consent before enrollment, and export attendance records.
