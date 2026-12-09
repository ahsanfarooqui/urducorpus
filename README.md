# Urdu Corpus

A small, hand-written **Urdu sentence corpus**: 221 everyday sentences, one per line, in UTF-8 Urdu script. It is useful for quick NLP experiments such as tokenisation, sentence segmentation, n-gram models, spelling or transliteration tests.

Example lines:

```
تم کدھر جا رہے ہو
میں اسلام آباد کی طرف روانہ ہوں
پاکستان میں بنیادی طور پر چند مسائل ہیں
```

## Loading

```python
with open("urducorpus.txt", encoding="utf-8") as f:
    sentences = [line.strip() for line in f if line.strip()]

print(len(sentences))
```

## Related projects

- [UQuAD: Urdu Question Answering Dataset](https://github.com/ahsanfarooqui/UQuAD---Urdu-Question-Answer-Dataset)
- [Urdu sentence segmentation](https://github.com/ahsanfarooqui/urdu-sentence-segmentation)
- [Urdu poetry n-grams](https://github.com/ahsanfarooqui/urdu-poetry-ngrams)
- [Urdu fake news detection](https://github.com/ahsanfarooqui/urdu-fake-news-naive-bayes)

## License

Released under **CC0 1.0 Universal** (public domain). See [LICENSE](LICENSE).
