# IHM Seascape

Deze repository ondersteunt data-verkenning en analyse voor de Noordzee en het medegebruik van offshore windparken. De werkinstructies voor AI-agents staan in [`AGENTS.md`](AGENTS.md). Lees deze instructies voor je een taak start.

## Aan de slag

Volg deze stappen om BeaconIHM op je eigen computer te testen. BeaconIHM geeft de agent toegang tot de test instantie van IHM data.

### Vereisten

- [Visual Studio Code](https://code.visualstudio.com/) (actuele versie).
- [Git](https://git-scm.com/downloads).
- Een GitHub-account met toegang tot GitHub Copilot.
- De VS Code-extensies **GitHub Copilot Chat**, **Python** en **Jupyter**.
- Python 3.10 of nieuwer, om de notebooks uit te voeren.

### 1. Clone de repository

1. Open VS Code.
2. Open het Command Palette (`Ctrl+Shift+P`) en voer **Git: Clone** uit.
3. Voer `https://github.com/maris-development/IHM_seascape.git` in.
4. Kies een map. Klik op **Open** als VS Code erom vraagt.
5. Klik op **Yes, I trust the authors** als VS Code om workspace trust vraagt.

Je kunt ook de terminal gebruiken:

```bash
git clone https://github.com/maris-development/IHM_seascape.git
code IHM_seascape
```

### 2. Voeg de BeaconIHM MCP-server toe

De BeaconIHM MCP-server staat op `https://beacon-ihm.maris.nl/mcp`.

1. Open het Command Palette en voer **MCP: Add Server** uit.
2. Kies **HTTP (HTTP or Server-Sent Events)**.
3. Voer de URL `https://beacon-ihm.maris.nl/mcp` in.
4. Voer de servernaam `BeaconIHM` in. Gebruik exact deze naam, omdat `AGENTS.md` ernaar verwijst.
5. Kies **Workspace**. VS Code maakt het bestand `.vscode/mcp.json`.

Je kunt `.vscode/mcp.json` ook zelf maken:

```json
{
  "servers": {
    "BeaconIHM": {
      "type": "http",
      "url": "https://beacon-ihm.maris.nl/mcp"
    }
  }
}
```

Start daarna de server:

1. Open `.vscode/mcp.json`.
2. Klik op **Start** boven de regel `BeaconIHM`.
3. Klik op **Trust** als VS Code vraagt of je de server vertrouwt.

Controleer de server met **MCP: List Servers** en kies `BeaconIHM`. De status moet **Running** zijn.

### 3. Gebruik de agent in Copilot Chat

1. Open Copilot Chat (`Ctrl+Alt+I`).
2. Kies de modus **Agent** in de lijst met modi.
3. Klik op het icoon **Tools** en controleer dat de `BeaconIHM`-tools aan staan. De tools zijn `list_tables`, `describe_table`, `run_sql` en `export_query`.
4. Controleer dat de instelling `chat.useAgentsMdFile` aan staat. De agent leest dan `AGENTS.md` automatisch.
5. Typ een vraag in de chat.

De agent toont eerst kandidaat-bronnen en vraagt om bevestiging. De agent haalt pas data op na jouw bevestiging.

### 4. Genereer een notebook

1. Kies een Python-omgeving voor het notebook met **Python: Select Interpreter**.
2. Vraag de agent om een notebook. Gebruik het woord "notebook" in je vraag.
3. Bevestig de bronnen die de agent voorstelt.
4. Open het nieuwe notebook in de map `notebooks/`.
5. Kies een kernel en voer de cellen uit.

Voorbeeldvragen:

- `Welke data is beschikbaar in BeaconIHM?` (data-overzicht)
- `Maak een notebook over de temperatuur in de Noordzee.` (notebook)
- `Maak een notebook over vis rond windparken.` (notebook)

De agent antwoordt standaard in het Nederlands. Je kunt je vraag in het Nederlands of Engels stellen.

## Werken met deze repository

Afhankelijk van de vraag kan de agent:

- een overzicht geven van beschikbare data en tabellen;
- een Jupyter-notebook maken om een onderzoeksvraag te beantwoorden;
- een kort antwoord geven op basis van beschikbare data.

![alt text](image.png)

## Bronnen en referentiemateriaal

Beleids- en referentiemateriaal over het medegebruik van offshore windparken staat in [`references/medegebruik/`](references/medegebruik/). Het overzichtsbestand verwijst naar de bijbehorende beleidsdocumenten en onderwerpdocumenten.

## Projectbestanden

- `AGENTS.md` — werkinstructies voor AI-agents.
- `workflows/` — stapsgewijze workflows voor data-verkenning en notebook-generatie.
- `.vscode/mcp.json` — MCP-serverconfiguratie die je maakt in de stappen van "Aan de slag".
- `references/medegebruik/` — beleids- en referentiemateriaal over medegebruik van offshore windparken.
- `notebooks/` — bestaande en nieuw gegenereerde Jupyter-notebooks.
