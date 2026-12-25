# X tret solutions
Windows için ekrandaki soruyu çözen uygulama.

## EXE alma
1. GitHub'da yeni repo aç, bu klasörün **içindekileri** yükle (.github klasörü dahil).
2. Actions sekmesi > "EXE derle" bitince en alttan XTretSolutions dosyasını indir.

Bilgisayarda derlemek için (Python 3.12):

    pip install -r requirements.txt
    python main.py --icon
    pyinstaller --onefile --noconsole --icon icon.ico --name XTretSolutions main.py

## Kullanım
- İlk kullanımda Gemini API anahtarı istenir: https://aistudio.google.com/apikey
  Anahtar %APPDATA%\XTretSolutions\gemini_key.txt içine düz metin olarak kaydedilir. GitHub'a yükleme.
- Soruyu Çöz: mouse işlem bitene kadar kilitlenir. Oto Mod: kilitlenmez (işlem sırasında mouse'a dokunma).
- ESC her an durdurur.
- Ekran görüntüsü Gemini API'ye gönderilir; açıkta şifre veya kişisel bilgi bırakma.
- Yalnızca ana ekran okunur, sayfa kaydırılmaz. Cevaplar yanlış olabilir.
- Yapay zekâ yardımının yasak olduğu sınav ve ödevlerde kullanma.
