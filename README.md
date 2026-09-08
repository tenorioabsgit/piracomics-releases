# PiraComics — downloads

Leitor de quadrinhos offline para Android. Lê `.cbz`, `.cbr` e `.pdf`, e abre
pacotes `.zip` e `.rar` com vários quadrinhos dentro. Sem anúncios, sem conta,
sem internet.

**Página de download:** https://tenorioabsgit.github.io/PiraComics-releases/

Este repositório existe só para distribuir o aplicativo: guarda a página e os
APKs de cada versão. O código-fonte não está aqui.

## Baixar

Pegue o `.apk` da versão que quiser em [Releases](../../releases), ou pela
página acima, que lista todas com data, tamanho e o que mudou.

Ao abrir o arquivo, o Android vai pedir permissão para instalar de fonte
desconhecida — é o normal para um app que não vem da loja.

## Conferir o que você baixou

Cada versão publica o SHA-256 do APK. Para comparar:

```
# Windows
certutil -hashfile piracomics-1.0.0.apk SHA256

# Linux e macOS
sha256sum piracomics-1.0.0.apk
```

Se o valor bater com o da página, o arquivo é exatamente o que foi publicado.

## Atualizar

Todas as versões são assinadas com a mesma chave, então a nova instala por cima
da anterior e a sua biblioteca importada continua lá. Não precisa desinstalar.

Requer Android 7 (API 24) ou mais novo.
