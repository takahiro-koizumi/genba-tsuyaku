# 現場通訳

建設現場で、日本語と実習生の言葉（ベトナム語・インドネシア語・シンハラ語など）を声で通訳する web アプリです。

**https://takahiro-koizumi.github.io/genba-tsuyaku/**

- 翻訳は Claude API（Anthropic）です。APIキーは、使う人が自分の端末の「設定」で入れます。このリポジトリにキーは入っていません。キーはその端末のブラウザにだけ保存されます。
- 音声入力はブラウザの音声認識です（iPhone は Safari、Android とパソコンは Chrome）。読み上げは端末の声です。
- ページが通信するのは api.anthropic.com だけです（Content-Security-Policy で制限しています）。
- `vendor/` は Anthropic の公式 TypeScript SDK（@anthropic-ai/sdk 1.7.0）とその依存です。ライセンスは `vendor/THIRD_PARTY_LICENSES.txt` にあります。
