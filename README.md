# 🦜 Pirrone Farm - Sito Web Ufficiale

## Allevamento Professionale di Uccelli Esotici

Un sito web premium e professionale per Pirrone Farm, allevamento di uccelli esotici situato a Salandra, provincia di Matera, Basilicata.

---

## 📋 Caratteristiche

### Design Premium
- **Estetica moderna e pulita** con palette di colori naturali
- **Animazioni fluide** e transizioni eleganti
- **Design responsive** ottimizzato per tutti i dispositivi
- **Effetti parallax** e animazioni al scroll

### Sezioni Principali

1. **Hero Section**
   - Immagine hero di impatto con voliera professionale
   - Headline accattivante con call-to-action

2. **La Nostra Filosofia**
   - Valori dell'allevamento etico
   - Card interattive con icone
   - Focus su cura veterinaria e habitat naturali

3. **Specie Disponibili**
   - Grid responsive di 13 specie
   - Card interattive con effetti hover
   - Immagini di alta qualità

4. **Consigli per la Cura**
   - Articoli su alimentazione, habitat, salute e addestramento
   - Design accattivante su sfondo gradient

5. **Contatti**
   - Form di contatto completo
   - Informazioni di contatto
   - Validazione JavaScript

6. **Footer**
   - Link rapidi
   - Social media
   - Informazioni legali

---

## 🐦 Specie Disponibili

- Canarino Giallo
- Canarino Rosso
- Canarino Portoghese
- Canarino Spagnolo
- Canarino Bianco
- Passero del Giappone
- Diamante di Gould
- Passero del Bengala
- Parrocchetto Monaco
- Parrocchetto dal Collare
- Cocorita
- Calopsite
- Rosella

---

## 🛠️ Tecnologie Utilizzate

- **HTML5** - Struttura semantica
- **CSS3** - Styling moderno con variabili CSS
- **JavaScript Vanilla** - Interattività e animazioni
- **Google Fonts** - Tipografia premium (Cinzel + Inter)
- **Font Awesome** - Icone professionali

---

## 📁 Struttura del Progetto

```
sito-pirrone/
├── index.html              # Pagina principale
├── css/
│   └── style.css          # Stili CSS completi
├── js/
│   └── main.js            # JavaScript interattivo
├── images/
│   ├── hero/              # Immagini hero
│   ├── birds/             # Immagini uccelli
│   ├── logo/              # Logo
│   ├── care/              # Immagini consigli
│   └── facilities/        # Immagini strutture
├── .agent/
│   └── workflows/
│       └── implementation-plan.md
└── README.md
```

---

## 🚀 Come Visualizzare il Sito

### Opzione 1: Apri direttamente
Fai doppio click su `index.html` per aprire il sito nel browser.

### Opzione 2: Server locale (raccomandato)
Per una migliore esperienza, usa un server locale:

```bash
# Con Python 3
python -m http.server 8000

# Con Node.js (http-server)
npx http-server

# Con PHP
php -S localhost:8000
```

Poi apri `http://localhost:8000` nel browser.

---

## 🎨 Personalizzazione

### Colori
I colori sono definiti come variabili CSS in `css/style.css`:

```css
:root {
  --primary-green: hsl(140, 35%, 45%);
  --wood-brown: hsl(30, 25%, 55%);
  --soft-blue: hsl(200, 40%, 75%);
  --cream: hsl(40, 30%, 92%);
  ...
}
```

### Font
Puoi cambiare i font modificando l'import in `index.html` e le variabili in CSS:

```css
:root {
  --font-heading: 'Cinzel', serif;
  --font-body: 'Inter', sans-serif;
}
```

---

## 📧 Configurazione Form di Contatto

Il form è attualmente configurato per la validazione lato client. Per inviare email:

### Opzione 1: FormSubmit.co (Gratuito)
1. Cambia l'action del form in `index.html`:
```html
<form action="https://formsubmit.co/tua-email@example.com" method="POST">
```

### Opzione 2: Netlify Forms
1. Aggiungi `netlify` attribute al form
2. Deploy su Netlify

### Opzione 3: Backend PHP
Crea un file `send-email.php` sul server per gestire l'invio.

---

## 🌐 Deploy

### Netlify (Raccomandato)
1. Crea account su [Netlify](https://www.netlify.com/)
2. Collega il repository o fai drag & drop della cartella
3. Il sito sarà live in pochi secondi!

### Vercel
1. Crea account su [Vercel](https://vercel.com/)
2. Importa il progetto
3. Deploy automatico

### GitHub Pages
1. Crea repository su GitHub
2. Carica i file
3. Abilita GitHub Pages nelle settings

---

## ✅ Ottimizzazioni SEO

Il sito include:
- ✅ Meta tags ottimizzati
- ✅ Open Graph tags per social media
- ✅ Struttura HTML semantica
- ✅ Alt text per tutte le immagini
- ✅ Heading hierarchy corretta
- ✅ Mobile-friendly e responsive
- ✅ Performance ottimizzate

---

## 📱 Responsive Breakpoints

- **Mobile**: < 768px
- **Tablet**: 768px - 1024px
- **Desktop**: > 1024px
- **Large Desktop**: > 1440px

---

## 📞 Informazioni di Contatto

**Pirrone Farm**
- 📍 Indirizzo: Salandra, Provincia di Matera, 75017, Basilicata
- 📞 Telefono: [+39 320 319 2988](tel:+393203192988)
- 📧 Email: info@pirronefarm.it

---

## 📝 Note per lo Sviluppo Futuro

### Immagini Placeholder
Alcune specie utilizzano immagini placeholder. Sostituisci con foto reali degli uccelli:
- Canarino Portoghese
- Canarino Spagnolo  
- Canarino Bianco
- Passero del Giappone
- Passero del Bengala
- Parrocchetto Monaco
- Parrocchetto dal Collare
- Calopsite
- Rosella

### Funzionalità Future
- [ ] Blog per articoli sulla cura degli uccelli
- [ ] Galleria fotografica avanzata
- [ ] Sistema di prenotazione visite
- [ ] Area riservata clienti
- [ ] Multilingua (Inglese)
- [ ] Integrazione e-commerce per accessori

---

## 📄 Licenza

© 2025 Pirrone Farm. Tutti i diritti riservati.

---

## 🙏 Crediti

- **Design & Development**: Antigravity AI
- **Fonts**: Google Fonts
- **Icons**: Font Awesome
- **Images**: AI Generated + Custom Photography

---

**Creato con ❤️ per Pirrone Farm**
