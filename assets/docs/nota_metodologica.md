# Nota metodológica — Mapa de uso e cobertura do solo, qualidade da água e potencial de poluição difusa (Jundiaí/SP e entorno)

**Elaboração:** dezembro de 2026 · **Portfólio de Dayane Cunha** · **CRS:** SIRGAS 2000 / UTM 23S (EPSG:31983)
**Recorte:** Jundiaí completo e entorno imediato (aprox. 47,13°W–46,70°W; 23,36°S–23,03°S), cobrindo as bacias do rio Jundiaí, do ribeirão Jundiaí-Mirim e do rio Capivari no trecho de interesse.
**Ordem de apresentação:** Mapa 1 — pressão urbana e atividades; Mapa 2 — poluição difusa. Os nomes de arquivo históricos foram mantidos estáveis para não quebrar links; vale a numeração dos títulos dos mapas.

## Fontes e anos

| Tema | Fonte | Ano/coleção | Uso no mapa |
|---|---|---|---|
| Limites municipais | IBGE, Malha Municipal (arquivo de SP) | 2025 | Limite de Jundiaí (431,162 km²) e municípios do entorno |
| Uso e cobertura do solo | MapBiomas Brasil, Cobertura 30 m | Coleção 11, ano 2025 (série 1985–2025) | Classes agrupadas em 9 grupos cartográficos |
| Hidrografia | ANA/SNIRH, Base Hidrográfica Ottocodificada (BHO) via serviço Atlas2020 | 2017 | Drenagem completa (7.853 trechos no recorte) e hidrografia principal |
| Pontos de monitoramento | CETESB, Apêndice A da rede de monitoramento | 2022 | 11 pontos com coordenadas oficiais/documentadas |
| Qualidade da água | CETESB, Apêndice M — média anual dos índices de qualidade | 2018–2023 | IQA médio anual por ponto; mapa exibe 2023 |
| Enquadramento | Decreto estadual nº 10.755/1977; Deliberação CRH nº 202/2017; CONAMA nº 357/2005 | 1977/2017/2005 | Classes de referência citadas no texto complementar |

**Transparência de acesso (MapBiomas):** o asset oficial da Coleção 11 no Google Earth Engine exige conta e o GeoTIFF oficial no Drive compartilhado não permitiu leitura por janela neste ambiente. O recorte foi obtido de espelho público do GeoTIFF nacional Coleção 11/2025 e validado contra as estatísticas municipais oficiais da Coleção 11: em Jundiaí, as áreas por classe do raster diferem das oficiais em geral por menos de ~1% (ex.: Formação Florestal 15.835,5 ha no raster vs. 15.833,82 ha oficial; Área Urbanizada 10.200,2 vs. 10.189,65 ha). O dado é MapBiomas Coleção 11/2025; apenas a via de acesso foi alternativa.

## Agrupamento do uso e cobertura do solo

Códigos MapBiomas agrupados: Formação florestal (3, 4, 5, 6, 7, 49); Vegetação herbácea/arbustiva e áreas úmidas (11, 12, 29, 32, 50, 77, 84); Pastagem (15); Agricultura (18, 19, 20, 35, 39, 40, 41, 46, 47, 48, 62); Silvicultura (9); Mosaico de usos (21); Área urbanizada (24); Outras áreas não vegetadas e mineração (23, 25, 30, 75, 91); Corpo d'água (31, 33). Cores seguem a legenda oficial da Coleção 11.

Em Jundiaí (2025, estatísticas municipais oficiais): formação florestal 36,7%; área urbanizada 23,6%; mosaico de usos 19,1%; pastagem 13,3%; agricultura somada ≈4,0%; silvicultura 1,5%; água 0,8%.

## Modelo de potencial de poluição difusa (triagem)

Grade de 30 m alinhada ao raster MapBiomas reprojetado. Score por célula:

- **Peso do uso/cobertura:** área urbanizada e outras áreas não vegetadas/mineração = 5; agricultura = 4; mosaico de usos = 3; pastagem = 2; silvicultura = 1; vegetação herbácea/arbustiva, formação florestal e água = 0.
- **Proximidade da drenagem** (BHO 2017 rasterizada): até 30 m = +4; até 100 m = +2; até 300 m = +1.
- **Margem sem vegetação** florestal/herbácea a até 30 m do curso d'água: +2.
- **Pressão urbana** (até 300 m de área urbanizada, fora dela): +1.
- **Proximidade de confluência/nó** da rede até 300 m: +1.
- Corpo d'água: score 0.

**Classes:** baixo = score 0–4; médio = 5–7; alto = ≥8.
**Resultado:** recorte inteiro — baixo 39,5%, médio 44,8%, alto 15,7%. Município de Jundiaí — baixo 40,3% (17.360,7 ha), médio 45,7% (19.718,3 ha), alto 14,0% (6.046,6 ha).

**Recorte e realce visual no Mapa 2 (poluição difusa):** para facilitar a leitura e preservar a visibilidade do uso do solo, a classe de alto potencial é exibida em rosa sutil hachurado, com contorno rosa-escuro e halo cartográfico de 45 m, apenas dentro de um corredor de 2 km de cada lado do rio Jundiaí principal (limite tracejado no mapa). O modelo foi calculado para a área toda; fora do corredor também pode haver alto potencial. O recorte/realce não altera a classe modelada, a área calculada nem a estatística municipal de 14,0% em alto potencial.

**Pontos prioritários de verificação em campo (PV-01 a PV-10):** células de alto potencial a até 100 m da drenagem, ranqueadas por score médio local em janela de ~300 m, participação de usos antrópicos no entorno e diversificação espacial (espaçamento mínimo de 1,8 km), com justificativa registrada nos atributos da camada.

## Qualidade da água

Os 11 pontos CETESB do recorte (JUMI00100, JUMI00250, JUMI00500, JUMI00800, CPIV02030, JUNA02125, JUNA02150, JUNA03230, JUNA03250, JUNA03500, JUNA03600) são simbolizados pelo **IQA médio anual de 2023** (Apêndice M), nas faixas paulistas: 80–100 Ótima; 52–79 Boa; 37–51 Regular; 20–36 Ruim; 0–19 Péssima. Códigos antigos (pré-reenquadramento) constam no atributo `codigo_antigo`. A série longa 2018–2023 (48 registros de média anual) acompanha o projeto em CSV e no GeoPackage; anos sem valor publicado simplesmente não têm linha — nenhum valor foi interpolado ou inventado. Pontos a jusante fora do recorte (ex.: JUNA03720, Indaiatuba/Itaici) não foram plotados.

Leitura: Jundiaí-Mirim mantém IQA Boa nos quatro pontos (57–78 em 2023), coerente com manancial Classe 1 até a captação; o rio Jundiaí cai de 60–63 em Campo Limpo Paulista para 38 (Várzea Paulista, Regular) e 35/33/30 (Jundiaí/Itupeva, Ruim), indicando que o trecho urbano ainda não sustenta, de forma estável, a qualidade esperada da Classe 3.

**Sentido do fluxo e posição do ponto IQA 35:** nos trechos ANA da camada de hidrografia principal, ordenados por área de montante e com geometria orientada para jusante, o rio Jundiaí corre no recorte de leste para oeste/noroeste. A sequência de IQA médio anual de 2023 é Campo Limpo Paulista 60/63 → Várzea Paulista 38 → Jundiaí 35 (ponte da Av. Antônio Frederico Ozanan) → Itupeva 33 → Itupeva 30. As setas laranja nos dois mapas indicam esse sentido. O ponto IQA 35 **não** está a jusante da maior concentração mapeada de indústrias/postos de combustível de Jundiaí: projetando os registros OSM no eixo do rio Jundiaí, dentro de 2 km do rio há 12 registros a montante do ponto 35 e 122 a jusante dele. Essa contagem é apenas leitura cartográfica de projeção no eixo, não bacia de contribuição exata; além disso, a base OSM foi extraída só para Jundiaí, sem Campo Limpo Paulista/Várzea Paulista, de modo que o montante está sub-representado. A maior concentração mapeada fica a jusante/lateral ao trecho seguinte, incluindo áreas que drenam para tributários e para o Jundiaí-Mirim, cuja foz também é a jusante do ponto 35. Portanto, não se deve afirmar que o IQA 35 é ruim por estar a jusante do polo industrial de Jundiaí. A leitura defensável é que o rio já chega ruim ao ponto 35 depois do trecho urbano de Campo Limpo/Várzea e do leste de Jundiaí; depois passa pela maior concentração mapeada de atividades e segue ruim em Itupeva (33/30), compatível com pressão urbana/industrial acumulada ao longo do percurso, sem provar causalidade nem acusar empresas específicas. Esgoto, drenagem pluvial, efluentes, vazão e poluição difusa também influenciam.

## Limitações

- **Potencial ≠ poluição comprovada.** O modelo é triagem espacial para priorizar verificação em campo; não mede carga, concentração nem identifica fontes.
- MapBiomas a 30 m não resolve APP estreita, drenagem pluvial, ligações clandestinas, extravasamentos, ETEs, outorgas, vazão, declividade, solo, chuva nem práticas agrícolas.
- A BHO 2017 pode não representar canalizações e ocupações recentes; o ribeirão Jundiaí-Mirim não veio nomeado no atributo da BHO neste recorte (rótulo posicionado sobre o curso identificado pelos pontos CETESB).
- IQA é índice composto e média anual: mascara eventos de chuva (first flush) e não substitui parâmetros individuais (OD, DBO, nutrientes, coliformes) nem o acompanhamento formal das metas de enquadramento.
- Coordenadas CETESB têm precisão de segundos de arco (≈30 m); descrições históricas de pontos foram resumidas quando citavam empresas.
- O projeto QGIS foi construído programaticamente (XML) sem QGIS instalado neste ambiente: caminhos são relativos e a simbologia segue o esquema do QGIS 3.x, mas a abertura deve ser conferida na primeira utilização (ver README).

## Interpretação

O alto potencial concentra-se nas margens e faixas próximas à drenagem com uso antrópico e sem vegetação ripária mapeada — exatamente onde a água da chuva encontra o curso d'água com menos filtro. Cruzado com o IQA, o mapa sugere duas frentes: proteger preventivamente o Jundiaí-Mirim (manancial Classe 1 com IQA Boa) e atacar, no trecho urbano do rio Jundiaí, a combinação de drenagem pluvial sem tratamento, margens ocupadas e eventuais brechas pontuais, para consolidar a Classe 3 conquistada em 2017. O texto complementar detalha essa leitura, as opções de mitigação e os cenários futuros.

**Ressalva de vigência (conferência posterior no Apêndice A 2024):** o ponto JUNA03230 (ex-JUNA02100), presente na série histórica e no IQA médio de 2023, não aparece listado no Apêndice A 2024; na sequência de Várzea Paulista surge JUNA02200, sem confirmação oficial localizada de que seja substituto/relocação. O mapa mantém JUNA03230 como registro histórico de 2023, com a ressalva gravada nos atributos; antes de tratá-lo como ponto vigente, confirmar no InfoÁguas/SIMQUA da CETESB. As categorias do IQA seguem a nomenclatura CETESB (Ótima, Boa, Regular, Ruim, Péssima).

## Mapa 1 — Pressão urbana e atividades (registros públicos mapeados)

**Fonte:** OpenStreetMap via Overpass API (licença ODbL), extração em 17/12/2026 (timestamp da base 19:42–19:44 UTC), bbox de consulta −23,30 a −23,08 / −47,05 a −46,78, com `out center tags`. Tags consultadas: `amenity=car_wash`, `car_wash=yes`, `shop=car_repair|car_parts|tyres|car_detail`, `amenity=fuel`, `landuse=industrial|commercial|retail`, `man_made=works`. O recorte de análise foi restringido ao município de Jundiaí (IBGE 2025), porque a consulta não cobre todo o entorno do mapa com a mesma completude. Não foi localizada base municipal aberta georreferenciada de alvarás/licenças de Jundiaí para download; o Balcão do Empreendedor é sistema de licenciamento por processo, sem camada pública de estabelecimentos.

**Resultado:** 198 registros mapeados em Jundiaí — 104 áreas industriais (centroides de polígonos `landuse=industrial`), 6 plantas industriais (`man_made=works`), 70 postos de combustível, 5 oficinas, 3 borracharias/pneus, 1 autopeças, 2 lava-rápidos, 6 áreas de varejo e 1 comercial. **Viés de completude severo:** postos de combustível e áreas industriais são bem mapeados pela comunidade OSM; lava-rápidos e oficinas estão fortemente submapeados (2 e 5 registros, incompatíveis com a presença real desse comércio em Jundiaí). Portanto a camada é “registros públicos mapeados”, não censo; ausência no mapa não é ausência real, e nenhum registro é prova de irregularidade ou despejo.

**Densidade:** grade hexagonal de 1 km (raio 500 m) recortada a Jundiaí (740 hexágonos; 106 com ao menos 1 registro; 4 com 6+). Atributos incluem contagem total, postos de combustível, indústria, fração/área urbanizada MapBiomas 2025 e densidade por km² urbanizado (quando área urbanizada ≥0,05 km²). Classes do mapa: 1–2, 3–5 e 6+ registros.

**Cruzamentos exploratórios:** 66,7% dos registros estão a até 300 m da drenagem mapeada (BHO 2017) e 22,2% a até 100 m; pela classe do modelo difuso no ponto, 166 em médio, 29 em alto e 3 em baixo potencial — esperado, pois atividades se concentram na mancha urbana, onde o modelo também pontua alto. Em buffers de 2 km ao redor dos pontos CETESB (contando só registros de Jundiaí), o trecho urbano do rio Jundiaí com IQA 35 reúne 26 registros e o ponto a jusante em Itupeva com IQA 33 reúne 18 (indústria próxima ao limite municipal), enquanto a captação do Jundiaí-Mirim (IQA 78) tem 8 e pontos a montante fora de Jundiaí têm 0 por construção do recorte. A correlação de Spearman entre contagem em 2 km e IQA foi ρ=−0,05 (p=0,89; n=11): **sem associação demonstrável** com esta base e este desenho. A leitura defensável é de pressão urbana acumulada ao longo do percurso — o rio já chega ruim ao IQA 35, a maior concentração mapeada de Jundiaí fica a jusante dele e o IQA segue ruim em Itupeva —, não de causalidade de lava-rápidos, postos de combustível ou indústria isoladamente; esgoto doméstico, efluentes industriais licenciados, vazão, drenagem pluvial, poluição difusa e histórico de ocupação também influenciam o IQA.

**Uso recomendado:** triagem para fiscalização/regularização e educação ambiental, sempre cruzando com cadastro municipal/alvarás, licenças CETESB, rede de drenagem e inspeção em campo antes de qualquer conclusão sobre um estabelecimento.
