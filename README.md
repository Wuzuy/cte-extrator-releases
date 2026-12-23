# Extrator CTE — releases e manifesto

Este repositório público guarda **apenas** o manifesto assinado e os
executáveis das versões do Extrator CTE. O código-fonte fica no repositório
privado de desenvolvimento.

- `manifest.json` — manifesto da versão mais recente, assinado com RSA-PSS
  (SHA-256). A chave pública correspondente está embutida no aplicativo.
- **Releases** — executável `CteExtrator.exe` (arquivo único auto-contido,
  Windows 10/11 64 bits, assemblies ofuscados).

## Como o app se atualiza

Ao abrir, o Extrator CTE lê `manifest.json`, confere a assinatura digital, a
versão, o tamanho e o SHA-256 do executável baixado e só então pergunta se
pode reiniciar para aplicar a atualização. Nada é instalado se a assinatura ou
o hash não conferirem.

URL do manifesto:

```
https://raw.githubusercontent.com/Wuzuy/cte-extrator-releases/main/manifest.json
```

## Direitos autorais e licença

**© 2026 Lucas Matheus Lima Sandin (Wuzuy) — Todos os direitos reservados.**

O Extrator CTE é software proprietário, licenciado para uso pessoal do titular
autorizado. É proibida a cópia, distribuição, modificação, engenharia reversa
ou uso, no todo ou em parte, sem autorização prévia e por escrito do autor.
A licença completa acompanha o pacote (`LICENSE.txt`, ao lado do executável) e
está disponível no repositório de desenvolvimento. Este repositório não contém
código-fonte nem concede qualquer licença sobre o software.
