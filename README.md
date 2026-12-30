# Psühholoogia avastusretk

Eestikeelsed mitmeteemalised ülevaated põnevatest psühholoogiakatsetest, ideedest ja meetoditest. Iga jooks ühendab mitu valitud leidu, sisulise sünteesi ja ajas täienevad teemakirjed.

Uued leiud põhinevad ainult 1. jaanuaril 2026 või hiljem avaldatud materjalil. Vanemad allikad sobivad taustaks ja võrdluseks. Teemad ulatuvad Jungist ja meditatsioonist õppimise, mälu, kujutluse, loovuse ning seni avastamata suundadeni; need on lähtepunktid, mitte otsingu piirid. Iga leid ei pea lõppema eneseabiharjutusega. Varasemad ülevaated säilivad ajaloo osana.

## Sisu

- [intakes/](intakes/) — iga jooksu mitmeteemaline süntees, valitud leiud ja avaldamise seis.
- [topics/](topics/) — ajas täienevad teemakirjed, seosed ja lugemisrajad.
- [stories/](stories/) — terviklikud üksikteema lood koos allikate ja tõenduse selgitusega.
- [sources/processed.jsonl](sources/processed.jsonl) ja [sources/processed/](sources/processed/) — kogu läbitöötatud allikate register korduste vältimiseks.
- [templates/story.md](templates/story.md) — loo soovituslik kuju.
- [AGENTS.md](AGENTS.md) — uurimise, kirjutamise ja avaldamise juhised.

## Lood

- 2026-09-13 — [Kas unenäole saab anda ülesande?](stories/2026-09-13-kas-unenaole-saab-anda-ulesande.md): suhtlus magajaga, mõistatuste helivihjed ja loovuse uurimine uinumisel; mida tulemused näitavad ja mida veel mitte.

## Töökorraldus

Ajastatud ülevaadete käivitaja on ChatGPT, mitte GitHub Actions. Repo säilitab lood, allikad ja teemade ajaloo; lugeja saab ülevaate ka ChatGPT-s.

Enne uut jooksu loetakse värsket `main`-haru, varasemaid intake'e ja teemakirjeid, kogu allikaregistrit ning pooleliolevaid PR-e. Kasutaja 04.10.2026 juhise järgi loob agent sisutäienduse haru ja PR-i, kontrollib lõplikku diffi ning GitHubi nõudeid, merge'ib valmis PR-i ise ja kontrollib sisu `main`ist tagasi. Inimese käsitsi merge'i ootama ei jääda.

Avaldamise käik: `fresh main → branch → PR → diff/checks → merge → verify main → delete merged branch`. Repo automaatne harukustutus on sisse lülitatud. Nõutud kontrolle, review'sid ja muid GitHubi kaitseid järgitakse; konkreetne takistus raporteeritakse. Ajastatud töö avaldamisjuhis kasutab sama käiku.

Repo ei ole isiklik vaimse tervise päevik. Ära lisa vestlusajalugu, isiklikke terviseandmeid ega ligipääsutunnuseid.

## Mitmeteemalised ülevaated

- [2026-12-30 — töömälu tähelepanuvihje, elaboratiivne õppimine, digitaalne teadvelolek, unenäomõõtmine ja pahatahtlik loovus](intakes/2026-12-30.md). Viis 2026+ leidu seitsmest sisuliselt avatud suunast; täistekstita kujutluse ja unenäo emotsiooniregulatsiooni kandidaadid jäid kõrvale.

- [2026-09-13 — vari, WOOP, meditatsioon, taipamine ja vestlusküsimused](intakes/2026-09-13.md). Viis valitud leidu kuuest sisuliselt hinnatud suunast; praktilised rakendused ja kõrvale jäänud kandidaadid.
- [2026-09-16 — teadmislüngad, mälupalee, kõndiv loovus, distantseeritud sisekõne ja kehatunnetus](intakes/2026-09-16.md). Viis eri valdkonna leidu ning kaks teadlikult edasi lükatud „mindhack'i” kandidaati.
- [2026-09-23 — AI proovipartner, kognitiivne offloading, kehastatud kujutlus, füsioloogiline sünkroonsus ja lucid-dream vihjed](intakes/2026-09-23.md). Ainult 2026+ uus materjal; viis valitud leidu üheksast hinnatud suunast.
- [2026-09-30 — kompressiivne õppimine, automaatne väärtusõpe, kollektiivne intelligentsus, metakognitsioon ja VR-lucid treening](intakes/2026-09-30.md). Ainult 2026+ uus materjal; viis valitud leidu üheksast hinnatud suunast.

- [2026-10-04 — emotsiooni nimetamine, huumor enne õppimist ja arutelu audit](intakes/2026-10-04.md). Kolm 2026+ panust seitsmest hinnatud suunast; eristatud 2025 eeltrükkide taust.
- [2026-10-07 — mikropraktika harjumusplaan, 18-päevane meditatsioon, huumori sujuvus ja koormuse hilisem mõju](intakes/2026-10-07.md). Neli 2026+ leidu kümnest hinnatud suunast; 2025 eeltrükid ja repo-duplikaat jäid välja.
- [2026-10-14 — lühivideod ja mälu, defikseeriv loovus, unenäopäevik, tehisagendid ja heaolusekkumised](intakes/2026-10-14.md). Viis 2026+ leidu seitsmest sisuliselt avatud uuest suunast; tõlgenduslik duplikaat ja nõrk piloot jäid välja.
- [2026-10-21 — struktureeritud GenAI-treening, digihäiringu nulltulemus ning unenarratiivide võrgustruktuur](intakes/2026-10-21.md). Kolm 2026+ leidu seitsmest sisuliselt avatud suunast; 2025 eeltrükid, registriduplikaat ja täistekstita kandidaat jäid välja.
- [2026-10-28 — ajaline varjamine spordis, automaatne imiteerimine üle kultuuride ning muusika Jungi traditsioonis](intakes/2026-10-28.md). Kolm 2026+ leidu seitsmest avatud suunast; empiiriline, nulltulemuse ja ajaloolis-tõlgenduslik tõend on eristatud.
- [2026-11-18 — huvi ja pingutuse kulu, veebiloengu tähelepanuvihje, hipokampuse suhtekaart ning jagatud huumor](intakes/2026-11-18.md). Neli 2026+ leidu kaheksast avatud suunast; üks varasem ligipääsutakistus lahendati täisteksti kontrolliga.
- [2026-11-25 — ümbermõtestamise ajusignatuur, avatud platseebo ja loovus, paindlikkusmeelelaad ning kollektiivse mälu nihkuv lähtetase](intakes/2026-11-25.md). Neli 2026+ leidu seitsmest avatud suunast; kaks vana eeltrükiga ajakirjaversiooni jäid välja ja Jungi kandidaat ootele.
- [2026-12-02 — üksildus ja sündmusepiirid, vaimuseisundite järeldamine, teadvelolek spordis ning pulsitagasiside](intakes/2026-12-02.md). Neli 2026+ leidu seitsmest avatud suunast; kolm täistekstita kandidaati jäid ootele.
- [2026-12-09 — uudsus enne ülesannet, hetkeärevus ja ruumimälu, kodune kognitiivne treening, inimese–tehisaru loovus ning unenäo emotsioon](intakes/2026-12-09.md). Viis 2026+ leidu kaheksast avatud suunast; 2025 eelkäija eristati 2026 lisakatsetest ja üks varasem ligipääsutakistus lahenes.
- [2026-12-16 — involutsioon ja edukriteeriumid, virtuaalloodus, interotseptsioon ning mälu reaktiveerimine](intakes/2026-12-16.md). Neli 2026+ leidu kaheksast sisuliselt avatud suunast; eksperimentaalne, korrelatsiooniline ja teoreetiline tõend on eristatud.
- [2026-12-23 — atribuuditõlge, naeratuste sünkroonsus, sotsiaalse tagasiside nulltulemus ja lucid-teadlikkuse dünaamika](intakes/2026-12-23.md). Neli 2026+ leidu kaheksast avatud suunast; kaks täistekstita kandidaati ja üks registriduplikaat jäid välja.

## Teemakirjed

- [Jungi vari ja tunnistamata võimed](topics/sugavuspsuhholoogia/jungi-vari-ja-tunnistamata-voimed.md).
- [WOOP: soov, takistus ja plaan](topics/eesmargid/woop-soov-takistus-plaan.md).
- [Märkamine ja aktsepteerimine meditatsioonis](topics/meditatsioon/markamine-ja-aktsepteerimine.md).
- [N2-uni ja taipamine](topics/uni/n2-uni-ja-taipamine.md).
- [Küsimused ja jätkuküsimused tutvumisvestluses](topics/suhtlemine/kusimused-ja-jatkukusimused.md).
- [Seletusliku sügavuse illusioon](topics/metakognitsioon/seletusliku-sugavuse-illusioon.md).
- [Mälupalee ehk method of loci](topics/malu/malupalee-meetod.md).
- [Kõndimine ja ideede genereerimine](topics/loovus/kondimine-ja-ideede-genereerimine.md).
- [Distantseeritud sisekõne](topics/emotsioonid/distantseeritud-sisekone.md).
- [Kummikäte illusioon ja kehatunnetus](topics/taju-ja-kehatunnetus/kummikae-illusioon.md).
- [AI-proov keeruliseks vestluseks](topics/suhtlemine/ai-proov-keeruliseks-vestluseks.md).
- [Kognitiivne offloading ja sisemine mälu](topics/malu/kognitiivne-offloading-ja-sisemine-malu.md).
- [Interotseptsioon ja vaimne kujutlus](topics/kujutlus/interotseptsioon-ja-vaimne-kujutlus.md).
- [Visuaalne kontakt ja füsioloogiline sünkroonsus](topics/sotsiaalne-kognitsioon/visuaalne-kontakt-ja-fusioloogiline-sunkroonsus.md).
- [Helivihjed ja lucid-dream induktsioon](topics/uni/helivihjed-ja-lucid-dream-induktsioon.md).
- [Kompressiivne õppimine: hubid enne detaile](topics/oppimine/kompressiivne-oppimine-ja-hubid.md).
- [Automaatne väärtuse omistamine ebaolulistele tunnustele](topics/otsustamine/automaatne-vaartuse-omistamine.md).
- [Payoff-info ja kollektiivne intelligentsus](topics/sotsiaalne-oppimine/payoff-info-ja-kollektiivne-intelligentsus.md).
- [Domeenispetsiifiline metakognitsioon](topics/metakognitsioon/domeenispetsiifiline-metakognitsioon.md).
- [VR ja lucid-dream metakognitsioon](topics/uni/vr-ja-lucid-dream-metakognitsioon.md).

- [Emotsiooni nimetamine ja ümbermõtestamine](topics/emotsioonid/emotsiooni-nimetamine-ja-umbermotestamine.md).
- [Väärarusaamade parandamine ja huumor enne õppimist](topics/oppimine/vaararusaamade-parandamine-ja-huumor.md).
- [Kollektiivne Fermi-hindamine ja arutelu audit](topics/sotsiaalne-oppimine/kollektiivne-fermi-ja-arutelu-audit.md).
- [Vihjeplaan ja mikropraktika](topics/harjumused/vihjeplaan-ja-mikropraktika.md).
- [Huumori töötlemissujuvus ja sidusustunne](topics/huumor/tootlemissujuvus-ja-sidusus.md).
- [Kognitiivne koormus ja hilisem emotsionaalne töötlus](topics/emotsioonid/kognitiivne-koormus-ja-hilisem-tootlus.md).
- [Lühivideod, fragmentatsioon ja mälu](topics/oppimine/luhivideod-ja-fragmentatsioon.md).
- [Fikseerumisest vabastamine loovuses](topics/loovus/fikseerumisest-vabastamine.md).
- [Unenägude semantika, struktuur ja päevik](topics/uni/unenagude-semantika-ja-paevik.md).
- [Inimene ja tehisagent sotsiaalses suhtluses](topics/sotsiaalne-kognitsioon/inimene-ja-tehisagent.md).
- [Heaolusekkumiste võrdlus](topics/heaolu/sekkumiste-vordlus.md).
- [Struktureeritud GenAI-treening õppimisel](topics/oppimine/struktureeritud-genai-treening.md).
- [Digihäiringu nulltulemus täidesaatvates ülesannetes](topics/tahelepanu/digihairingu-nulltulemus.md).
- [Ajaline varjamine ja tegevuse ennetamine](topics/taju-ja-kehatunnetus/ajaline-varjamine-ja-ennetus.md).
- [Automaatne imiteerimine üle kultuuride](topics/sotsiaalne-kognitsioon/automaatne-imitatsioon-ule-kultuuride.md).
- [Muusika ja vastastikune osalus Jungi traditsioonis](topics/sugavuspsuhholoogia/muusika-ja-vastastikune-osalus.md).
- [Huvi ja pingutuse kulu õppimisel](topics/motivatsioon/huvi-ja-pingutuse-kulu.md).
- [Pingutusevihje veebiloengus](topics/oppimine/pingutuse-vihje-veebiloengus.md).
- [Relatsioonistruktuur ja järeldamine](topics/malu/relatsioonistruktuur-ja-jareldamine.md).
- [Jagatud huumorikogemus ja näoilmed](topics/huumor/jagatud-kogemus-ja-naoilmed.md).
- [Avatud platseebo ja loovustunne](topics/loovus/avatud-platseebo-ja-loovustunne.md).
- [Paindlikkusmeelelaad ja emotsionaalsed ressursid](topics/emotsioonid/paindlikkusmeelelaad-ja-emotsionaalsed-ressursid.md).
- [Nihkuv lähtetase ja kollektiivne mälu](topics/sotsiaalne-kognitsioon/nihkuv-lahtetase-ja-kollektiivne-malu.md).
- [Üksildus ja sündmuste segmenteerimine](topics/sotsiaalne-kognitsioon/uksildus-ja-sundmuste-segmenteerimine.md).
- [Vaimuseisundite järeldamine ja ajustimulatsioon](topics/sotsiaalne-kognitsioon/vaimuseisundite-jareldamine-ja-ajustimulatsioon.md).
- [Reaalajas pulsitagasiside ja liikumismotivatsioon](topics/motivatsioon/reaalajas-pulsitagasiside-ja-liikumismotivatsioon.md).
- [Uudsus, mälu ja hargnev mõtlemine](topics/oppimine/uudsus-malu-ja-hargnev-motlemine.md).
- [Hetkeärevus ja ruumimälu](topics/emotsioonid/hetkearevus-ja-ruumimalu.md).
- [Iseseisev arvutipõhine kognitiivne treening](topics/malu/iseseisev-kognitiivne-treening.md).
- [Involutsioon ja kitsad edukriteeriumid](topics/sotsiaalne-kognitsioon/involutsioon-ja-edukriteeriumid.md).
- [Virtuaalloodus ja taastavus](topics/heaolu/virtuaalloodus-ja-taastavus.md).
- [Meenutamine ja uneaegne mälureaktiveerimine](topics/oppimine/meenutamine-ja-unereaktiveerimine.md).
- [Atribuuditõlge ja valik](topics/otsustamine/atribuuditolge-ja-valik.md).
- [Sotsiaalne tagasiside ja pidurduskontroll](topics/tahelepanu/sotsiaalne-tagasiside-ja-pidurdus.md).
- [Tähelepanuvihje ja töömälu](topics/oppimine/tahelepanuvihje-ja-toomalumalu.md).
- [Elaboratiivne töötlus ja meenutamine](topics/oppimine/elaboratiivne-tootlus-ja-meenutamine.md).
- [Digitaalne teadvelolek ja paindlikkus](topics/meditatsioon/digitaalne-teadvelolek-ja-paindlikkus.md).
- [Sotsiaalärevus ja pahatahtlik loovus](topics/loovus/sotsiaalarevus-ja-pahatahtlik-loovus.md).


