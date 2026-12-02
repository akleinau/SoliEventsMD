<script setup lang="ts">
import { siteConfig } from '../constants/siteConfig.ts';

// CC-Lizenz-Badge
import byNcNd from '../assets/media/by_nc_nd.svg';

// Media (Sticker & Visitenkarten)
import stickerA7Gruen from '../assets/media/MD-teilt_Sticker_A7_grün.png';
import stickerA7Lila from '../assets/media/MD-teilt_Sticker_A7_lila.png';
import stickerA7Gelb from '../assets/media/MD-teilt_Sticker_A7_gelb.png';
import stickerA7Orange from '../assets/media/MD-teilt_Sticker_A7_orange.png';
import visitenkarteVorderseite from '../assets/media/MD-teilt_Visitenkarte_Vorderseite.png';
import visitenkarteRueckseite from '../assets/media/MD-teilt_Visitenkarte_Rückseite.png';

// Logos
import hauptlogoGruen from '../assets/logo/MD-teilt_Hauptlogo_grün.svg';
import alternativlogo1Gruen from '../assets/logo/MD-teilt_Alternativlogo_01_grün.svg';
import alternativlogo2Gruen from '../assets/logo/MD-teilt_Alternativlogo_02_grün.svg';

// Grafiken statisch definieren
const props = defineProps({
  media: {
    type: Array,
    default: () => [
      {
        id: 1,
        title: "Sticker A7 - grüne Variante",
        image: stickerA7Gruen,
        alt: "Grüner Sticker in A7 Format mit Aufschrift 'Kleidung tauschen? Dinge reparieren? Digital vernetzen? magdeburg-teilt.de'",
      },
      {
        id: 2,
        title: "Sticker A7 - lila Variante",
        image: stickerA7Lila,
        alt: "Lila Sticker in A7 Format mit Aufschrift 'Coole Leute treffen? Gemeinsam spielen? magdeburg-teilt.de'",
      },
      {
        id: 3,
        title: "Sticker A7 - gelbe Variante",
        image: stickerA7Gelb,
        alt: "Gelber Sticker in A7 Format mit Aufschrift 'Events entdecken? Digital vernetzen? magdeburg-teilt.de'",
      },
      {
        id: 4,
        title: "Sticker A7 - orangene Variante",
        image: stickerA7Orange,
        alt: "Orangener Sticker in A7 Format mit Aufschrift 'Essen retten? Zusammen futtern? magdeburg-teilt.de'",
      },
      {
        id: 5,
        title: "Visitenkarte - Vorderseite",
        image: visitenkarteVorderseite,
        alt: "Lila Vorderseite der Visitenkarte mit Aufschrift 'Willst du mit mir _________ teilen? - ja / nein / vielleicht'",
      },
      {
        id: 6,
        title: "Visitenkarte - Rückseite",
        image: visitenkarteRueckseite,
        alt: "Hell-Lila Rückseite der Visitenkarte mit Logo, QR-Code und Informationen über magdeburg-teilt.de",
      },
    ],
  },
  logos: {
    type: Array,
    default: () => [
      {
        id: 1,
        title: "Hauptlogo - grün",
        image: hauptlogoGruen,
        alt: "Grünes Hauptlogo von magdeburg-teilt.de",
      },
      {
        id: 2,
        title: "Alternativlogo 1 - grün",
        image: alternativlogo1Gruen,
        alt: "Grünes Alternativlogo 1 von magdeburg-teilt.de",
      },
      {
        id: 3,
        title: "Alternativlogo 2 - grün",
        image: alternativlogo2Gruen,
        alt: "Grünes Alternativlogo 2 von magdeburg-teilt.de",
      },
    ],
  },
});
</script>

<template>

    <div class="mx-5">
        <h1>GRAFIKEN ZUM BEWERBEN</h1>
        <div>
            Hier findest Du Grafiken, die Du nutzen kannst, um die Website zu bewerben. CC BY-NC-ND 4.0 (Attribution-NonCommercial-NoDerivatives) - Abwandlungen der Inhalte sind nur nach Rücksprache erlaubt.
            <br>
            <img :src="byNcNd" alt="CC BY-NC-ND" loading="lazy" />
            <br>
            Falls Du eine Idee für weitere Grafiken hast, schreib uns einfach <a href="mailto:kontakt@magdeburg-teilt.de"><b>» per Mail «</b></a> oder <a :href="siteConfig.feedbackFormUrl" target="_blank"><b>» per Feedback-Formular «</b><span class="visually-hidden"> (öffnet in neuem Fenster)</span></a>.
            <br><br>            
        </div>
        <section class="media-grid">
            <div v-for="item in media" :key="item.id" class="media-card">
                <img :src="item.image" :alt="item.alt" loading="lazy"/>
                <!-- download-Attribut bewirkt, dass die Datei heruntergeladen wird -->                
                <a :href="item.image" download class="download-btn">
                    Herunterladen ({{ item.title }})
                </a>
            </div>
        </section>
    <br>
        <section class="logo-grid">
            <div v-for="item in logos" :key="item.id" class="logo-card">
                <img :src="item.image" :alt="item.alt" loading="lazy" />
                <!-- download-Attribut bewirkt, dass die Datei heruntergeladen wird -->
                <a :href="item.image" download class="download-btn">
                    Herunterladen ({{ item.title }})
                </a>
            </div>
        </section>
        <br>
    </div>

</template>

<style scoped>

.impressum-container {
  height: 100%;
}
/* Grid sorgt für saubere nebeneinander-Darstellung, responsive */
.media-grid, .logo-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1.5rem;
}

.media-card, .logo-card {
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  padding: 1rem;
  gap: 1rem;
  text-align: center;
  display: flex;              /* neu */
  flex-direction: column;     /* neu */
}

.media-card img {
  max-width: 100%;
  height: auto;
  border-radius: 4px;
  object-fit: contain; 
}
.logo-card img {
  max-width: 100%;
  height: auto;
  max-height: 140px;
  border-radius: 4px;
  object-fit: contain; 
}

.download-btn {
  display: inline-block;
  margin-top: auto;
  padding: 0.5rem 1.25rem;
  background-color: #6d4aff;
  color: #fff;
  border-radius: 6px;
  text-decoration: none;
  font-weight: 600;
}
.download-btn:hover {
  opacity: 0.85;
}
</style>


