Stack choisie :
- Version autonome
    - Deno Fresh pour la partie back/front/api.
    - Deno Deploy pour la partie Hébergement / Cloud / Hosting
    - PG on Neon pour la partie data. La majeure partie du code métier est écrit en plpgsql, et donc intra PG.
        - Ce qui permet d'expérimenté côté FDW ( existe t-il pour Neon ? )
- Version Intégrée au projet PRIMMO
    - Angular / Deno / PG ( v14 )


LIP ( Learning In Progress ) :
- FDP
- dblink
- Neon / Git on Postgres
- Deno Deploy
- Deno Fresh > Shake Mental Model


Concepts Phares :
- Date range ( period ) / opérateurs spécifiques PG + class index
- Deno OAK
- algorithmie sympa ( complexe ). Boucles imbriquée ... O() ?