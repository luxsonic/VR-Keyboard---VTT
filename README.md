
# 🖊️ Multimodal VR Text Input: Gesture Keyboard + Voice-to-Text

This repository provides a unified VR text input system combining a **Word-Gesture Keyboard** and **Vosk-based Voice-to-Text** for immersive applications like VR collaboration, medical XR, and training simulations.

---

## ⚡ Quick Start

> ✅ Works in Unity 2022.3+ with XR Interaction Toolkit  
> 🎯 Supported platforms: PC VR (SteamVR, Oculus Link), Meta Quest 2/3 (OpenXR)

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/your-repo-name.git
   ```

2. **Open in Unity**
   - Unity version: `2022.3 LTS` or later (recommended)
   - Import the **XR Interaction Toolkit**
   - Set build target: `Android` for Quest or `PC, Mac & Linux` for desktop VR

3. **Play in XR**
   - Use controller or hand tracking for keyboard input
   - Speak into the mic for real-time transcription

---

## 🧠 Overview

This repository combines two complementary input systems:

### 1. ✍️ Word-Gesture Keyboard (based on `vitrivr-vr`)
- Swipe across letters to form words, similar to mobile gesture typing.
- Supports predictive suggestions and multiple layouts.

### 2. 🎙️ Vosk Voice-to-Text (based on `vosk-api`)
- Offline, real-time transcription using lightweight or full Vosk models.
- Ideal for privacy-sensitive or standalone VR apps.

Together, they form a **multimodal input framework** for intuitive VR text interaction.

---

## ✨ Features

### Word-Gesture Keyboard
- Gesture-based word typing using swipe or pinch input
- Predictive suggestions with hover-to-select
- Options menu: add custom words, resize keyboard, switch layouts
- Compatible with:
  - VR Controllers (trigger press)
  - XR Hand Tracking (pinch)

### Vosk Voice-to-Text
- Runs fully offline (no internet required)
- Adjustable accuracy (small or full model)
- Real-time feedback: `[PARTIAL]` + `[FINAL]` transcription
- Vocabulary restriction support for custom commands

### Combined Workflow
- Unified output into a single `TextMeshPro` field
- Users can switch between gesture typing and speech input seamlessly

---

## ⚙️ Setup

### 1. Import Prefabs & Scripts
- Drag the `WordGestureKeyboard` prefab into your scene
- Add `LiveVosk.cs` or `VoskSpeechToText.cs` to an empty GameObject

### 2. Configure the Keyboard
- Connect these scripts:
  - `DrawWord`, `HoverKeyboard` → keyboard root
  - `BestWordChooseManager.ChooseWord` → prediction alternatives
  - `EnterOptions`, `EnterLayoutChoose`, etc. → options menu
- Hook `Result` event → `TextMeshPro` field
- Hook `Delete` event → backspace handling

### 3. Configure Vosk
- Download a model (e.g., `vosk-model-small-en-us-0.15`)
- Place it under:
  ```
  Assets/StreamingAssets/VoskModels/vosk-model-small-en-us-0.15
  ```
- Import:
  - `Vosk.cs` C# API script
  - Platform-specific libs: `libvosk.dll`, `libvosk.so`
- In Inspector:
  - Set `modelPath`
  - Use `sampleRate = 16000`

### 4. Android/Quest Microphone Permission
```csharp
if (!UnityEngine.Android.Permission.HasUserAuthorizedPermission(UnityEngine.Android.Permission.Microphone))
{
    UnityEngine.Android.Permission.RequestUserPermission(UnityEngine.Android.Permission.Microphone);
}
```

---

## 🎮 Usage Guide

### ✍️ Gesture Input
- Enter keyboard area (it turns white)
- Hold **trigger** (controller) or **pinch** (hands)
- Swipe across characters → release on final letter
- Hover over predictions to select alternative

### 🎙️ Voice Input
- Speak naturally into headset mic
- Output appears in linked `TextMeshPro` or console
```
[PARTIAL] hel
[FINAL] hello world
```

### 🔁 Multimodal
- Swipe + speak = unified text output
- Flexible for various VR contexts

---

## 🧪 Example Applications

- **Medical XR**: Dictate notes while analyzing volumetric DICOM scans
- **Collaboration**: Use speech + typing during VR meetings
- **Training**: Voice commands + text input for simulations

---

## 🧭 Future Work

- Semantic voice commands (e.g., "next slice" in medical imaging)
- Better gesture tuning for XR Hand input
- Add support for local language models (e.g., whisper.cpp or on-device LLMs)

---

## 📁 Directory Structure

```
Assets/
├── WordGestureKeyboard/
│   ├── Prefabs/
│   ├── Scripts/
│   └── Layouts/
├── VoskIntegration/
│   ├── Scripts/
│   └── StreamingAssets/
│       └── VoskModels/
└── Scenes/
```

---

## 📜 License

MIT or your preferred open-source license.

---

## 🤝 Contributions

Feel free to open issues or submit pull requests. Feedback is welcome!
