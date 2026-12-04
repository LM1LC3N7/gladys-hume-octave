# gladys-hume-octave — abandoned (no-go)

**This integration will not be built.** The repository only holds the starter template and is archived.

## Why

Hume AI retired its text-to-speech API (Octave) on **2026-11-13**. Every TTS endpoint of `api.hume.ai`
(`/v0/tts`, `/v0/tts/file`, `/v0/tts/stream/json`, `/v0/tts/voices`) now answers `404` with the message
"This API was retired on 2026-11-13 and is no longer available" (checked on 2026-12-03), and the Hume
documentation no longer describes a TTS product. There is no Hume replacement to port to.

The `v1.0.1` release of this repository is a security patch of the template's lock file (`ws`), published by
mistake by a maintenance script: it contains no Hume code and the repository never had the store topic, so
nothing was ever listed in the Gladys integration store.

## Alternatives

Other text-to-speech integrations for Gladys announcements, from the same author:
[Cartesia](https://github.com/LM1LC3N7/gladys-cartesia),
[Deepgram Aura](https://github.com/LM1LC3N7/gladys-deepgram-aura),
[Inworld TTS](https://github.com/LM1LC3N7/gladys-inworld-tts) and
[Fish Audio](https://github.com/LM1LC3N7/gladys-fish-audio).

---

# gladys-hume-octave — abandonné (no-go)

**Cette intégration ne sera pas développée.** Le dépôt ne contient que le modèle de départ et il est archivé.

Hume AI a retiré son API de synthèse vocale (Octave) le **13 novembre 2026** : tous ses points d'entrée TTS
répondent `404` « This API was retired on 2026-11-13 » (vérifié le 2026-12-03), et Hume ne propose rien pour la
remplacer. La release `v1.0.1` est un correctif de sécurité du modèle publié par erreur par un script de
maintenance : elle ne contient aucun code Hume, et rien n'est jamais entré dans le store de Gladys.

Autres synthèses vocales pour Gladys : Cartesia, Deepgram Aura, Inworld TTS, Fish Audio (liens ci-dessus).
