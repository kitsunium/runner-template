# runner-template
Runner public de kitsunium : binaires seuls, jamais de sources.

## Comment un changement arrive sur main

Par `develop`, puis par une promotion que le propriétaire demande :
[kodflow/post-commit, flow/README.md](https://github.com/kodflow/post-commit/blob/main/flow/README.md).
Ce dépôt n'a pas de CI à lui : `post-commit` décide seul, sur la pull request comme
sur la promotion. Une exécution demandée par un autre dépôt prend ce que `main`
contient, donc un changement ne sert qu'après la promotion. Les fichiers `selftest.yml`
et `sweep.yml` viennent de kodflow/post-commit (`stub/runner-template/kitsunium/`), qui
ouvre ses synchronisations sur `develop`.
