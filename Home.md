Welcome to the forensic- wiki!
# Forensic入門
## ここでは現在進行形で勉強中のforensicの解き方をまとめる
### まず初歩的な tool　を使う
- まず　exiftool　を使う(ファイルのメタ情報を表示）
- 次に　strings を使う
### ちなみに暗号系は
- https://cyberchef.org/#recipe=ROT13(true,true,false,13)From_Base64('N-ZA-Mn-za-m0-9%2B/%3D',true,false)&input=Wm14aFozdE1OVUpmZFRWbE5WOXpkRE53TVRFeE1URXhZeUY5　
で大方解ける
### 次の手法
- png zsteg
- jpg steghide extract -sf (ファイル名）