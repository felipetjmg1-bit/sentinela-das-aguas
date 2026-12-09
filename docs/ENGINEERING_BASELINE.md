# Baseline de engenharia: Sentinela das Águas

> Documento de manutenção baseado no material público atual. Não representa certificação ou validação independente.

## Identificação e maturidade
- **Projeto:** Sentinela das Águas
- **Maturidade observada:** conceito e documentação
- **Responsável:** Impulso Digital Soluções em IA
- **Repositório:** https://github.com/felipetjmg1-bit/sentinela-das-aguas

## Escopo verificável
Proposta de monitoramento visual e alerta antecipado de enchentes e pontos de risco, com foco em Minas Gerais. A árvore pública examinada contém documentação e proposta técnica, mas não código da aplicação; portanto, não afirmar que há monitoramento em tempo real ou alertas operacionais.

## Arquitetura observável
A proposta descreve conceitualmente visão computacional, serviços de borda e processamento de alertas. Google Vertex/Vision AI e Cloudflare Workers aparecem como componentes pretendidos nos documentos, não como integrações comprovadamente implementadas. Não foi possível identificar stack executável a partir da árvore consultada.

## Reprodução e uso
Este repositório é documental. Consulte os PDFs e materiais em docs/. Não há comando de runtime verificável. Para evoluir, especificar interfaces, fontes de vídeo, requisitos de conectividade, retenção e critérios de alarme antes de iniciar implementação.

## Plano mínimo de validação
- [ ] Definir conjunto de dados com licença e anotação rastreáveis.
- [ ] Estabelecer métricas de detecção, falsos positivos e falsos negativos.
- [ ] Comparar com baseline simples e documentar condições ambientais.
- [ ] Definir protocolo de avaliação em campo e supervisão humana.
- [ ] Testar disponibilidade, latência, conectividade e falhas de sensores.
- [ ] Publicar relatório reproduzível antes de declarar desempenho.

## Segurança, privacidade e limites
Vídeo pode conter pessoas e propriedades privadas. Definir base legal, minimização, retenção, controle de acesso e mascaramento. Alertas devem ser tratados como apoio à decisão humana, nunca como garantia de prevenção de enchentes.

## Critérios de maturação
- [ ] Requisitos e arquitetura implementável documentados.
- [ ] Protótipo executável e instalação reproduzível.
- [ ] Testes automatizados e avaliação com dados de referência.
- [ ] Piloto de campo supervisionado e relatório de resultados.
- [ ] Changelog, versão e limitações atualizados.

## Manutenção
Separar claramente proposta, protótipo, piloto, implantação e validação independente. Atualizar este baseline quando houver código ou resultados novos.
