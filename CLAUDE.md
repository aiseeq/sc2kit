<!-- lex: собран из ~/.claude/codex/manifest/git-sc2kit-CLAUDE.md.yaml. Правь фрагменты в ~/.claude/codex/frag и запусти `lex build --codex ~/.claude/codex`; правку прямо в этом файле перенеси во фрагменты: `lex absorb --codex ~/.claude/codex <этот файл>` -->
# sc2kit

Go-библиотека для ботов StarCraft II: клиент, игровой цикл и наблюдение с ленивым разбором поверх официального протокола. Цель и состояние — `README.md`. Репозиторий публичный, MIT: ничего личного, имён и данных рабочих (клиентских) проектов в нём быть не должно (decisions `public-repo-names`).

- `api/` генерируется из `proto/` (коммит upstream закреплён в `proto/UPSTREAM`): правь `proto/` и запускай `graft generate`, `api/` руками не правь.
  Зачем: правка `api/` не теряется при следующей генерации
- Потребители — остальные `go.mod` в `~/git`, которым нужен `github.com/aiseeq/sc2kit` (`grep -l aiseeq/sc2kit ~/git/*/go.mod`). Тегов нет: последний коммит они берут псевдоверсией при своём `graft commit` (`modules.latest`). Меняешь публичный API — проверь, что они собираются.
  Зачем: правка публичного API не ломает ботов, которые берут последний коммит
- Trunk `main`.
