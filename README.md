### partner_gms para sapphire (LineageOS 23.2)

Fork de `lineageos4microg/android_vendor_partner_gms` mantido pela WF-DT-Sapphire para o Xiaomi Redmi Note 13 4G (`sapphire`, SM6225).
Este README substitui o texto generico do upstream e documenta como o microG esta integrado nesta ROM.

### Estado atual

| Item | Valor |
|---|---|
| Branch | `microg` |
| Commit atual | `019dfd7` |
| Release microG | `v0.3.18.252432` |
| GmsCore | `252432036` |
| FakeStore | `84022636` |
| GsfProxy | `v0.1.0` |
| F-Droid | removido de proposito |
| Assinatura | `PRESIGNED` (APKs oficiais, nao re-assinados pelo build) |

### Como esta integrado

- O manifest `WF-DT-Sapphire/local_manifests_sapphire@sapphire16` ja inclui:

```xml
<project path="vendor/partner_gms" name="android_vendor_partner_gms"
         remote="WF-DT-Sapphire" revision="microg" />
```

- A DT define `WITH_GMS := true` em `lineage_sapphire.mk`.
- O patcher da DT (`patches/functions/002_version_mk.sh`) adiciona o sufixo `-MicroG` a `LINEAGE_VERSION_SUFFIX` quando `WITH_GMS=true`.
- `products/gms.mk` inclui `GmsCore`, `GsfProxy` e `FakeStore`. Existem tambem variantes `gms_minimal`, `gms_go`, `gms_go_2gb`, `gms_eea_v2_type4c`, `gms_64bit_only` e `fi`, todas incluindo `gms.mk`.
- Os APKs nao sao versionados. `vendorsetup.sh` baixa e valida os tres componentes durante `source build/envsetup.sh`.

### Download e verificacao de assinatura

Os APKs vem dos releases oficiais do microG. O `vendorsetup.sh` espera o fingerprint:

```
9bd06727e62796c0130eb6dab39b73157451582cbd138e86c468acc395d14165
```

A verificacao usa o `apksigner.jar` do proprio tree, executado com o JDK 11 tambem do tree (commit `019dfd7`). Se o jar exigir Java mais novo que o do host, o script usa `prebuilts/jdk/jdk11/linux-x86/bin/java`. O exit status do apksigner e ignorado porque versoes novas imprimem os certificados e retornam 1; a comparacao do digest e a validacao real.

Se um APK ja existir, ele **nao** e re-baixado, mesmo que esteja desatualizado. Apague `GmsCore/GmsCore.apk`, `FakeStore/FakeStore.apk` ou `GsfProxy/GsfProxy.apk` e rode `source build/envsetup.sh` de novo para forcar o download.

### Signature spoofing

O README original observa que o LineageOS 18.1+ suporta signature spoofing **restrito**, entao patchar a fonte so seria necessario para spoofing **irrestrito**. A DT desta ROM aplica justamente o irrestrito: `patches/functions/001_signature_spoofing.sh` remove o bloco `if (!isDebuggable())` de `frameworks/base/services/core/java/com/android/server/pm/ComputerEngine.java`.

Isso permite que qualquer app, nao apenas apps do sistema, falsifique assinaturas. O microG nao exige esse modo. Se você quiser apenas o modo restrito, remova essa funcao da cadeia em `vendorsetup.sh` e recompile `frameworks/base` sem o patch.

### Relacao com o upstream

Esta fork **nao acompanha** o `master` do upstream. E um import unico de 21/11/2026 (`f52bd6a`, *Initial import (sem F-Droid)*). O upstream seguiu evoluindo em 24/11 e 04/12 com:

- `76bc2c4` — usar o JDK da arvore para o apksigner
- `4be9aa0` — ignorar o exit status do apksigner
- `b910713` — F-Droid 2.0.3, `additional_repos.xml/json` e outros produtos

Os dois primeiros foram portados aqui no commit `019dfd7`. O F-Droid e os repos adicionais foram deixados de fora de proposito. Nao faca merge cego com o `master` do upstream, porque isso reintroduziria esses componentes.

### Atualizando o microG

1. Atualize `.microg_release` e os arquivos `.version_code` de `GmsCore`, `FakeStore` e `GsfProxy`.
2. Apague os APKs ja baixados nas tres pastas.
3. Rode `repo sync` e `source build/envsetup.sh` para baixar e validar os novos APKs.
4. Confira o fingerprint reportado pelo `apksigner` antes de compilar.

### Problemas comuns

- **App nao aparece no launcher**: pode ser APK re-assinado ou sem assinatura depois de deodex. Veja a nota original do upstream sobre `LOCAL_REPLACE_PREBUILT_APK_INSTALLED` na documentacao do projeto.
- **Falha de signature mismatch**: apague o APK, verifique conectividade e se o release mantem o nome esperado, e rode `source build/envsetup.sh` de novo.
- **F-Droid nao instala**: nao faz parte desta fork. E uma decisao de mantenedor, nao um bug.
