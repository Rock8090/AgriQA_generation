# AgriQA_generation

Hindi question-answer pairs about farming, generated from the content of a YouTube expert programme. Practical farming advice in Hindi is often locked inside long videos. Turning it into question-answer pairs makes it searchable and usable for Hindi question-answering systems.

This repository holds a small sample: **12 pairs from one video** on growing cucurbit vegetables and planting new orchards. It does not include the generation code.

## Data format

The JSON file is a list with one object per video. The keys are in Hindi:

| Key | Meaning |
|---|---|
| `शीर्षक` | Video title |
| `स्रोत` | YouTube link to the source video |
| `प्रश्नोत्तर जोड़े` | List of question-answer pairs |
| `प्रश्न` | Question |
| `उत्तर` | Answer |

## Example

> **प्रश्न:** नए बाग लगाने के लिए कौन सा समय और विधि सबसे अच्छा है?
>
> **In English:** Which season and method are best for planting a new orchard?

The answer recommends the rainy season, with pits dug and manured beforehand, and drip irrigation.

## Load it

```python
import glob, json

with open(glob.glob("*.json")[0], encoding="utf-8") as f:
    videos = json.load(f)

for pair in videos[0]["प्रश्नोत्तर जोड़े"]:
    print(pair["प्रश्न"])
    print(pair["उत्तर"], end="\n\n")
```

## Limitations

- The sample is too small for training. It shows the format and the style of the pairs.
- The answers restate what was said in the video. Check crop and pesticide advice with a local agricultural expert before using it.
- Rights in the original video remain with its owner.
