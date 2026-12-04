# Repositórios OCA

Cada pasta é um submódulo Git preso a um commit da branch `18.0` da OCA. O commit em uso fica registrado no próprio repositório. Para conferir, use `git submodule status`.

| Repositório | Uso previsto |
|---|---|
| `l10n-brazil` | Localização brasileira (cadastro, fiscal, NF-e/NFC-e) |
| `stock-logistics-warehouse` | Estoque e armazéns |
| `stock-logistics-workflow` | Fluxos de estoque |
| `stock-logistics-barcode` | Código de barras |
| `stock-weighing` | Pesagem e fracionamento |
| `manufacture` | Produção |
| `product-attribute` | Atributos de produto |
| `account-payment` | Pagamentos |
| `account-financial-tools` | Ferramentas financeiras |

Os submódulos ficam no `addons_path` de `config/odoo.conf` como `/mnt/oca/<repositório>`. Estar no caminho não instala nenhum módulo: cada instalação é uma decisão separada.

## Baixar

Num clone novo:

```bash
git clone --recurse-submodules <url-do-repositório>
```

Num clone existente:

```bash
git submodule update --init --depth 1
```

## Atualizar a pinagem

Atualize um repositório por vez, numa branch própria, e valide no DEV antes do PR:

```bash
git submodule update --remote --depth 1 oca/<repositório>
git add oca/<repositório>
git commit -m "Atualiza OCA <repositório>"
```

Depois de atualizar, rode `-u` só nos módulos instalados que vieram desse repositório (veja "Atualizações e addons" no README principal).

## Regras

- Não edite arquivos dentro de `oca/`. Ajustes vão em `custom-addons/`, por herança.
- Para adicionar um repositório, confirme que ele tem a branch `18.0` e inclua `/mnt/oca/<repositório>` no `addons_path`. Lembre que o `config/odoo.local.conf` de cada ambiente também precisa dessa mudança.
- Alguns módulos exigem bibliotecas Python que a imagem `odoo:18` não tem; o `l10n-brazil` é um exemplo. Elas entrarão numa imagem própria quando o primeiro desses módulos for instalado.
