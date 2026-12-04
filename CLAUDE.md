# Portfólio · Larissa Feltrin

Site pessoal em `larissa.feltrintech.com.br`, em português (`/`) e inglês (`/en`).
O que o projeto faz, como rodar e a estrutura de pastas: [README.md](README.md).

## Stack

Laravel 13 + Filament 5 (painel em `/admin`), MySQL, PHPUnit. Sem front-end
compilado: CSS puro em `public/css/portfolio.css`, views Blade em
`resources/views/secoes/` (uma por seção da página).

## Para quem o site fala

O portfólio é voltado a **empresas que contratam desenvolvedora PJ** (projeto
fechado, alocação, manutenção de sistema). Textos novos seguem esse tom: o que a
empresa ganha, e não "estou aberta a vagas". Nada de "júnior".

## Onde está cada texto

| O quê | Onde | Vai para produção com |
|---|---|---|
| Textos fixos (título, sobre, contato, rótulos) | `lang/{pt_BR,en}/site.php` | o deploy |
| Habilidades, e-mail, links | `config/portfolio.php` | o deploy **+ `php artisan config:cache`** |
| Projetos e experiências | banco (`projetos`, `experiencias`) | o painel `/admin` |

- Todo texto existe nos **dois idiomas**. Mudou um, muda o outro.
- Campos traduzíveis do banco são JSON `{"pt_BR": ..., "en": ...}` (trait `Traduzivel`).
- Habilidade nova que não aparece no site depois do deploy é o cache de configuração:
  rodar `php artisan config:cache` no servidor.

## Conteúdo: o banco manda, o seeder só cria banco novo

O conteúdo publicado é editado pelo painel. O `ConteudoSeeder` guarda uma cópia
para subir um banco do zero, mas **rodar o seeder em produção regrava os textos
de todos os projetos** com os do arquivo, perdendo o que foi editado no painel.

Projeto novo: adicionar no `ConteudoSeeder` (para o banco novo) **e** cadastrar em
produção pelo `/admin`, ou inserir só ele pelo tinker:

```bash
php artisan tinker --execute '
$s = new Database\Seeders\ConteudoSeeder;
$p = collect((new ReflectionMethod($s, "projetos"))->invoke($s))->firstWhere("slug", "SLUG");
App\Models\Projeto::updateOrCreate(["slug" => "SLUG"], $p + ["ordem" => N, "publicado" => true]);'
```

Projeto da empresa onde a Larissa trabalha usa `OrigemProjeto::Empresa` (o site
avisa que o produto é da empresa e não promete código). Projeto dela é `Proprio`.

## Testes

`php artisan test` (banco `portfolio_test` no MySQL; não roda em SQLite). O GitHub
Actions roda os testes e o Pint a cada push.

## Git

Uma branch por tarefa a partir da `main`, push, e a Larissa faz o merge pelo
GitHub. Nunca commitar direto na `main`. O `gh` não está instalado na máquina
dela: o PR é aberto pelo link de comparação do GitHub.
