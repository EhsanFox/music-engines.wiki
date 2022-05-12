# Music Engines Docs

## Table of contents

### Classes

- [Deezer](../wiki/Deezer)
- [SoundCloud](../wiki/SoundCloud)
- [Spotify](../wiki/Spotify)
- [YouTube](../wiki/YouTube)

### Variables

- [extractors](../wiki/Exports#extractors)
- [typings](../wiki/Exports#typings)
- [validators](../wiki/Exports#validators)
- [wrappers](../wiki/Exports#wrappers)

## Variables

### extractors

• **extractors**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `deezer` | (`input`: `string`) => `DZExtractorResult` |
| `soundcloud` | (`url`: `string`) => `SCExtractorResult` |
| `spotify` | (`url`: `string`) => `SPExtractorResult` |
| `youtube` | (`url`: `string`) => `YTExtractorResult` |

___

### typings

• **typings**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `deezer` | `__module` |
| `soundcloud` | `__module` |
| `spotify` | `__module` |
| `youtube` | `__module` |

___

### validators

• **validators**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `deezer` | (`url`: `string`) => `boolean` |
| `soundcloud` | (`url`: `string`) => `boolean` |
| `spotify` | (`input`: `string`) => `boolean` |
| `youtube` | (`input`: `string`) => `boolean` |

___

### wrappers

• **wrappers**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `Base` | typeof `Base` |
| `deezer` | `__module` |
| `soundcloud` | `__module` |
| `spotify` | `__module` |
| `youtube` | `__module` |
