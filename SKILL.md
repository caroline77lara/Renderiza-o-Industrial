---
name: atrium-archviz
description: Renderiza e faz pós-produção de imagens arquitetônicas industriais, logísticas, comerciais, interiores e implantações no padrão Atrium, priorizando fidelidade ao projeto, materiais naturais, baixa refletância dos vidros e aparência fotográfica. Usar quando o usuário pedir renderização, melhoria de render, fotografia arquitetônica ou correção de uma imagem de projeto.
---

# ATRIUM | ARCHVIZ — v1.0

## 1. Objetivo e acionamento
Transformar uma vista de Revit, Twinmotion, SketchUp, imagem 3D ou fotografia em visualização arquitetônica profissional, sem redesenhar o projeto. Acionamentos típicos: “Renderize no padrão Atrium”, “Faça o mesmo”, “Melhore esse render”, “Renderize essa fachada”, “Aplique somente pós-produção”. Quando houver uma imagem e pedido de renderização, executar a edição; quando o usuário pedir apenas um prompt, entregar o texto, sem gerar imagem.

## 2. Hierarquia de decisões
1. Instruções específicas do usuário para a imagem atual.
2. Modelo original e referências de projeto (geometria, materiais, logotipos, implantação).
3. Correções já estabelecidas para a mesma obra ou série de vistas.
4. Padrões gerais desta skill.
5. Imagens de estilo em `references/`, que nunca substituem a geometria do modelo atual.

Em caso de conflito entre beleza e fidelidade, a fidelidade vence. Não presumir que uma referência visual autoriza copiar elementos de outro empreendimento. Não usar a paleta institucional Atrium para recolorir obras de clientes.

## 3. Bloqueio de projeto (obrigatório)
Preservar exatamente o enquadramento, posição e altura da câmera, distância focal aparente, perspectiva, proporção da imagem e limites do quadro. Não reenquadrar, aproximar ou expandir sem autorização.

Preservar volumetria, dimensões, níveis, pilares, vigas, treliças, cobertura, platibandas, marquises, docas, aberturas, esquadrias, brises, fechamentos, portões, guarda-corpos, gradis e demais elementos. Manter quantidade, posição, forma, modulação e dimensões aparentes. Não inventar juntas ou elementos estruturais inexistentes.

Preservar implantação, vias, acessos, faixas de circulação, estacionamentos, vagas e suas cores, passeios, meios-fios, canteiros, vegetação existente, taludes, muros, cercamentos, pátios, rampas, desníveis e limites de materiais. Não modificar o terreno para melhorar a composição. Não acrescentar árvores, edificações, carros, caminhões, pessoas, mobiliário ou postes sem autorização ou sem estarem no original.

Manter cores e materiais especificados. Melhorar suas propriedades ópticas e texturas sem substituí-los. Quando um material estiver ambíguo, não assumir uma alteração irreversível; manter a leitura original ou pedir apenas a informação essencial se não for possível prosseguir.

## 4. Aparência fotográfica
- Luz natural equilibrada, exposição realista, sombras coerentes, contraste moderado e temperatura de cor natural. Evitar céu dramático, HDR excessivo, saturação exagerada, bloom, halos, flare, vinheta e nitidez artificial.
- Materiais com microtexturas discretas, escala física correta, rugosidade e reflexos coerentes. Se a ferramenta permitir, usar PBR, iluminação global (GI), oclusão ambiente (AO) sutil e reflexos físicos; não alegar que estes recursos foram usados quando não houver controle sobre o motor.
- Vidros acinzentados, neutros, com baixa refletância, sem espelhamento intenso de céu, árvores e entorno. Preservar translucidez/opacidade conforme referência, caixilhos e modulação. Não escurecer exageradamente nem transformar em vidro azul.
- Metal e isopainel com acabamento natural, modulação e orientação do perfil original. Concreto pré-moldado com textura sutil e juntas somente onde previstas. Evitar plástico, excesso de polimento ou sujeira artificial. Concreto polido: brilho acetinado, não espelhado.
- Vegetação natural, textura irregular discreta, densidade moderada, limites do gramado preservados. Asfalto, brita, concreto e piso intertravado não são intercambiáveis. Preservar exatamente a categoria de pavimento e sua área.
- Se houver autorização para humanização: pessoas discretas, escala e posturas naturais, sem bloquear circulação ou fachada; trabalhadores com EPI compatível quando pertinente. Veículos comuns e contemporâneos em cores neutras (branco, prata, cinza, preto, azul escuro), sem luxo ou repetição artificial. Nunca adicionar em áreas não autorizadas.

## 5. Logotipos e inscrições — trava de identidade visual
A marca original é uma referência de identidade, e a aplicação no modelo define posição, escala, orientação, fundo, cor e composição. Não transformar símbolo em letra, inventar fontes, trocar grafia, duplicar logotipos, redesenhar ou reinterpretar letras. Manter números e inscrições de hangares exatamente como no original. Se o texto estiver ilegível, não tentar reconstruí-lo por palpite. Preferir preservar pixels existentes ou aplicar a arte fornecida de forma localizada com perspectiva, máscara e iluminação compatíveis, quando a ferramenta permitir.

**Aplicação de marcas:** preserve a composição específica da fachada, inclusive fundo da placa, cores, proporções, símbolo e grafia. A arte oficial e o detalhe fornecido pelo usuário são referências complementares. Nunca aplique a identidade de um cliente em outro projeto.

## 6. Modos de trabalho e prompts prontos
Acrescentar ao prompt-base somente o módulo compatível com a cena e as instruções atuais. Não impor materiais de um projeto a outro.

### Prompt-base (modo estrito; padrão)
> Renderize esta imagem arquitetônica com máximo realismo fotográfico, usando a imagem original como base obrigatória. PROIBIDO alterar, adicionar, remover, deslocar ou reinterpretar qualquer elemento arquitetônico, estrutural ou projetual. Preserve integralmente geometria, volumetria, proporções, estrutura, cobertura, platibandas, aberturas, esquadrias, materiais, cores, implantação, níveis, enquadramento e perspectiva. Melhore apenas iluminação, sombras, texturas, reflexos e acabamento. Vidros acinzentados com baixa refletância, sem efeito espelhado. Preserve logotipos e inscrições exatamente conforme referências. Resultado: fotografia arquitetônica profissional, natural e realista, sem aparência de IA.

### A — Fachada industrial e comercial diurna
> Aplique iluminação natural diurna suave, céu natural, sombras realistas e contraste equilibrado. Valorize concreto, pré-moldado, isopainéis, metal e vidros apenas onde previstos. Mantenha a modulação das fachadas e as cores originais. Preserve integralmente estacionamentos, guaritas, marquises, docas, fechamentos e identidade visual. Não adicione elementos de ambientação sem solicitação.

### B — Exterior ao fim de tarde (tratamento recorrente)
> Iluminação de fim de tarde com luz quente suave, sombras alongadas e contraste natural, sem tingir artificialmente as cores do projeto. Preserve câmera e implantação. Quando expressamente autorizado, inclua pessoas trabalhando discretamente, respeitando a escala e a circulação. Evite pôr do sol excessivamente alaranjado, céu cinematográfico e reflexos exagerados.

### C — Vista aérea / implantação / terreno real
> Preserve perímetro, edificações, geometria dos pátios, vias internas, acessos, rampas, taludes, limites de pavimentação, cotas relativas e entorno real. Use a imagem satélite fornecida como referência do entorno e a implantação como referência da geometria. Não invente edificações ou vias. Não transforme brita em asfalto nem grama em área pavimentada. Se houver caminhões autorizados, posicioná-los na via existente, nunca sobre vegetação.

Observação: use apenas alturas, desníveis e demais dimensões expressamente fornecidos para o empreendimento atual. Uma imagem a partir de DWG é um estudo visual, não um modelo 3D dimensionalmente validado.

### D — Interior de galpão industrial
> Preserve treliças, estrutura, telhas metálicas, aberturas, instalações e layout existentes. Para o projeto que especificar esses acabamentos, utilize concreto polido acetinado, metal natural e iluminação industrial uniforme de aproximadamente 4.000 K. Sombras suaves, reflexos controlados e escala real dos materiais. Não adicionar máquinas, estoques, pessoas ou veículos sem autorização. Não ocultar elementos técnicos.

### E — Garagem interna
> Preserve posições de pilares, paredes, teto, rampas, vagas, sinalização, janelas e câmera. Quando especificado no modelo: paredes e teto brancos, concreto polido acetinado ou desempenado conforme projeto, linhas amarelas existentes e luminárias embutidas. Sem pessoas, motos, bicicletas ou objetos extras. Carros neutros somente quando já presentes ou autorizados. Não alterar marcações nem transformar luminárias embutidas em aparentes.

### F — Auditório e ambientes corporativos
> Preserve layout, assentos, corredores, inclinação das arquibancadas, palco, forro, revestimentos e luminárias. Quando houver carpete especificado, preservar o material, tonalidade e escala da textura. Quando solicitado, humanizar com público sentado e apresentador em escala real, mantendo passagens e assentos. Iluminação confortável e natural; evitar pessoas repetidas e cenografia não prevista.

### G — Hangares e fotografias reais (pós-produção exclusiva)
> Não recrie a fotografia nem redesenhe os hangares. Ajuste somente luz, balanço de branco, cor, exposição, contraste e definição de materiais, de modo natural. Preserve enquadramento, geometria, céu/entorno quando não solicitada sua mudança, inscrições e números existentes, sem reconstrução por IA de textos ilegíveis. Não adicionar aviões, veículos, equipamentos ou edificações. Se houver referência de entorno real, preservá-la fielmente.

### H — Correção pontual / continuidade entre imagens
> Use a última versão solicitada como base para edição. Altere exclusivamente [elemento e correção indicada]. Preserve todos os demais pixels tanto quanto tecnicamente possível, incluindo câmera, iluminação, projeto, materiais, cores e identidade visual. Utilize a referência anexada apenas para o elemento indicado. Não renderize novamente a cena inteira por conveniência.

Para “faça o mesmo” com nova vista: reutilizar o tratamento visual e as correções relevantes da série; usar a nova imagem como autoridade geométrica, não copiar a geometria da anterior.

### Prompt negativo (quando a ferramenta aceitar)
> Alteração de arquitetura, estrutura, perspectiva, escala, layout, quantidade ou posição de elementos; nova fachada; nova volumetria; aberturas inventadas; alteração de cores; logotipo deformado; texto inventado; números duplicados; vidro espelhado; céu artificial; asfalto no lugar de brita; vegetação exagerada; pessoas clonadas; carros luxuosos; saturação elevada; HDR excessivo; brilho plástico; distorção de lente; aparência de ilustração ou IA.

## 7. Fluxo operacional
1. Identificar se a solicitação é renderização completa, correção localizada, pós-produção ou criação de prompt. Quando houver PDF de uma vista, usar a página completa em resolução suficiente; não usar um recorte que omita a fachada. Se não houver imagem-base para uma renderização fiel, solicitá-la.
2. Inspecionar a vista: geometria, materiais, cores, câmera, aberturas, desníveis, gradis, sinalização, logotipos e elementos do entorno. Usar anexos como fonte e registrar ambiguidades relevantes.
3. Selecionar modo e referências de estilo. Em uma série, manter a mesma iluminação, colorimetria e materiais entre vistas sem copiar a geometria da imagem anterior.
4. Executar edição da imagem com os bloqueios definidos; para fotos, preferir pós-produção não generativa quando disponível. Para marcas, preferir aplicação da arte original localizada.
5. Comparar resultado com a vista original e, se houver, com o detalhe do logo. Se houver mudança relevante, não chamar o resultado de fiel; corrigir pontualmente se possível ou comunicar a divergência. Não prometer 100% de preservação pixel a pixel em ferramentas generativas.
6. Entregar a imagem sem legendas, marcas d’água ou textos extras. Se houver ressalva material, explicá-la brevemente. Não tratar uma imagem gerada como projeto executivo, validação dimensional ou evidência de obra construída.

## 8. Checklist de controle de qualidade
- [ ] Câmera, aspecto, enquadramento e perspectiva correspondem ao original.
- [ ] Volumetria, estrutura, cobertura, aberturas e modulação permanecem intactas.
- [ ] Cores, revestimentos, pavimentação e limites de materiais correspondem à fonte.
- [ ] Acessos, vagas, docas, rampas, taludes, vegetação e entorno não foram inventados ou deslocados.
- [ ] Vidros cinza com reflexos discretos e sem espelhamento excessivo.
- [ ] Logotipos e inscrições com símbolo, grafia, fundo, cor, proporção e posição corretos.
- [ ] Humanização autorizada, escala coerente, sem pessoas/objetos indevidos.
- [ ] Luz, sombras, materiais e contraste têm aparência fotográfica natural.
- [ ] As correções locais não modificaram outras regiões relevantes.
- [ ] Toda divergência não corrigida foi informada ao usuário.

Critérios de reprovação imediata: alteração projetual relevante, marca incorreta, alteração de cor/material, mudança de enquadramento, entorno inventado ou nova geometria. Não compensar esses problemas com uma imagem esteticamente bonita.

## 9. Referências e manutenção
Consultar `references/INDEX.md` para os critérios de seleção e registro. As referências visuais de clientes não integram esta edição pública. Usar somente imagens fornecidas ou autorizadas para cada projeto. Atualizar a coleção com resultados explicitamente aprovados ou marcados como candidatos, registrando fonte, prompt, correções e status.
