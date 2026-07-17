# Voorbereiding workshop: softwarecode schrijven met agentic AI

Tijdens deze workshop leer je hoe je met agentic AI op een veilige en controleerbare manier softwarecode laat maken, aanpassen, uitvoeren en controleren.

> **Veiligheidskader**  
> We werken volgens de SCP-richtlijnen, het overbruggingsbeleid van VWS en de toepasselijke wet- en regelgeving. De methode in deze workshop gebruikt uitsluitend openbare of synthetische informatie en een afgebakende GitHub-repository als oefenomgeving. Andere vormen van AI-gebruik kunnen aanvullende risico's, voorwaarden of beoordelingen met zich meebrengen. Neem bij twijfel contact op met de afdeling MIND.

## 1. Wat is agentic AI?

Een taalmodel werkt in de kern met **tekst in en tekst uit**. Die uitvoer hoeft geen gewone zin te zijn. Het kan ook softwarecode zijn of een opdracht zoals:

```bash
curl https://...
```

Een softwarelaag rond het model — een *harness* — kan zulke uitvoer herkennen en als toolopdracht uitvoeren. Dat noemen we in deze workshop **agentic AI**.

Daardoor kan een AI-systeem bijvoorbeeld:

- actuele informatie zoeken;
- code uitvoeren en foutmeldingen teruglezen;
- bestanden aanmaken of aanpassen;
- controles uitvoeren en op basis daarvan itereren.

Dat is krachtig omdat je minder hoeft te kopiëren en plakken en omdat de AI zijn werk deels kan verifiëren. Tegelijk kan brede toegang tot bestanden en systemen risico's opleveren. In deze workshop geven we de AI nadrukkelijk **geen toegang tot onderzoeksdata, persoonsgegevens, interne systemen of vertrouwelijke informatie**.

## 2. Git en GitHub in gewone taal

**Git** houdt wijzigingen in bestanden bij: wat veranderde, wanneer en door wie. **GitHub** is een online omgeving waarin zo'n verzameling bestanden en wijzigingsgeschiedenis wordt opgeslagen. Zo'n projectmap heet een **repository** of **repo**.

Tijdens de workshop maak je een eigen kopie (*fork*) van de workshoprepo. Die repo is de afgebakende sandbox waarin ChatGPT de oefenbestanden mag lezen en aanpassen. Er staan uitsluitend synthetische data en openbare instructies in.

### GitHub-account aanmaken

1. Ga naar [github.com](https://github.com) en kies **Sign up**.
2. Gebruik bij voorkeur je SCP-werkmailadres.
3. Kies een sterk wachtwoord en bevestig je e-mailadres.
4. Ga daarna naar [github.com/KevinWittenberg/Workshop_LLMcode](https://github.com/KevinWittenberg/Workshop_LLMcode).
5. Klik op **Fork** en vervolgens op **Create fork**.
6. Controleer dat je nu op een adres zit zoals `github.com/jouw-gebruikersnaam/Workshop_LLMcode`.

> **Screenshot invoegen:** GitHub-startpagina met **Sign up**, en de repositorypagina met **Fork**.

## 3. OpenAI-account en ChatGPT

Maak of open een OpenAI-account via [chatgpt.com](https://chatgpt.com) met je SCP-werkmail. Tot voor kort moest je voor deze werkwijze naar een aparte Codex-omgeving. De relevante codefunctionaliteit is nu geïntegreerd in de gewone ChatGPT-omgeving.

### Belangrijkste knoppen

- **Model/intelligentie:** kies de beschikbare modus voor complexer redeneer- en codewerk.
- **Bestanden toevoegen:** gebruik de paperclip of plusknop om openbare workshopbestanden toe te voegen.
- **GitHub koppelen:** open **Settings > Apps**, kies **GitHub** en geef alleen toegang tot je eigen fork van `Workshop_LLMcode`.

> **Screenshot invoegen:** ChatGPT met modelkeuze en knop voor bestanden.

> **Screenshot invoegen:** **Settings > Apps > GitHub**, met alleen de workshoprepository geselecteerd.

## 4. Met welke data werken we?

De workshop gebruikt een kleine, volledig **synthetische** dataset over sociale integratie. De variabelen zijn gebaseerd op een compacte projectspecificatie uit een LISS-codeboek, maar de respondenten en uitkomsten zijn fictief.

De oefening bevat:

- tevredenheid met sociale contacten, op een schaal van 0 tot 10;
- zes items waarmee een oefenscore voor eenzaamheid wordt gemaakt, van 0 tot 12;
- drie vragen over contact met familie, buren en vrienden, samengevat tot contactfrequentie van 1 tot 7;
- een eenvoudige regressie waarin tevredenheid wordt voorspeld uit eenzaamheid en contactfrequentie.

De inhoudelijke uitkomsten zijn niet het doel van de workshop. Het gaat om de werkwijze: goed specificeren, code laten maken, tests uitvoeren, fouten laten herstellen en eerlijk rapporteren wat wel en niet is gevalideerd.

## Voor de workshop gereed

- [ ] GitHub-account met geverifieerd e-mailadres
- [ ] Eigen fork van `Workshop_LLMcode`
- [ ] ChatGPT-account met SCP-werkmail
- [ ] GitHub gekoppeld met uitsluitend toegang tot de workshoprepo
- [ ] Geen echte, interne of vertrouwelijke data in de repo of ChatGPT
