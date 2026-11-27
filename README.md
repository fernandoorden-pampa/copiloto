# Copiloto

Asistente de voz para el auto, en castellano rioplatense, pensado para cuando no tenés CarPlay. Es una app web gratis que se instala en el iPhone (o Android) desde el navegador. No usa claves ni IA paga.

**Abrir:** https://fernandoorden-pampa.github.io/copiloto/

## Qué le podés pedir
- "Llevame a casa" / "Navegá a Av. Corrientes 1234" (Google Maps o Waze)
- "Poné La Renga" / "Poné música" (Spotify)
- "¿Cómo está el clima?" / "¿Va a llover mañana?" / "Clima en Córdoba"
- "Buscame nafta cerca" / "Tengo hambre" / "Buscame una farmacia"
- "Llamá a mamá" / "Mandale a Juan que llego en 10" (WhatsApp)
- "¿Cómo está el tránsito?" / "¿A cuánto está el dólar?" / "¿Qué hora es?"
- Lo que no entiende, lo busca en Google.

## Instalar en el iPhone
1. Abrí el link en **Safari**.
2. Compartir → **Agregar a pantalla de inicio**.
3. En Ajustes ⚙️ cargá casa, trabajo y contactos (se guardan solo en el teléfono).

## Cómo funciona
Todo corre en el teléfono: reconocimiento y voz del sistema (Web Speech API), reglas propias para entender el pedido, Open-Meteo para el clima, DolarAPI para el dólar y links directos a Maps, Waze, Spotify, WhatsApp y Teléfono. También acepta `?q=` en la URL (ej. `?q=llevame a casa`), útil para un Atajo de Siri.
