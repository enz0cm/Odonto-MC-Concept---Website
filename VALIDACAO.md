# Validação da versão de desenvolvimento

Verificações executadas em Chromium headless, com servidor HTTP local. A bateria final passou nas 80 verificações automatizadas, além dos cenários complementares abaixo. Nenhum site foi publicado e nenhuma mensagem foi enviada a contatos da clínica.

- Documento em português, um único H1, IDs únicos e destinos internos existentes.
- Duas entidades `Dentist` no JSON-LD, com dados de cada unidade.
- Nomes, CRO, endereços, CEP, telefones, atendimento particular e horários confrontados com o briefing.
- Navegação em 375, 768 e 1440 pixels; correção da largura intrínseca dos mapas para eliminar rolagem horizontal.
- Texto ampliado a 200% em 375, 768 e 1440 pixels sem rolagem horizontal; reflow equivalente a zoom de 200% de 1440 para 720 pixels CSS.
- Menu móvel: abertura, fechamento, estado acessível, teclado e retorno de foco com Escape.
- Seleção de unidade: diálogo, fechamento e retorno de foco; números e mensagens codificadas dos dois WhatsApps; contexto dos três tratamentos em destaque.
- Expansões de tratamentos e perguntas frequentes; navegação manual da galeria.
- Mapas: nenhum carregamento externo inicial; criação sob demanda com título e endereço correspondente. Links de rota independentes.
- Conteúdo e seleção de unidade disponíveis sem JavaScript.
- Arquivos locais existentes, carregamento das fontes, ausência de erros de JavaScript e de requisições locais com falha.
- Revisão automatizada das combinações de cores de texto e fundo utilizadas; foco visível. Isso não substitui uma auditoria completa de acessibilidade ou teste com leitor de tela.
- Suporte do hero testado no navegador com dados sintéticos em memória, sem salvar imagens fictícias no projeto: foto prioritária, enquadramento ajustável, controles reais de vídeo sem autoplay e alternativa estática com movimento reduzido.

## Limites

As fotos e a logo visíveis na conversa não ficaram disponíveis como arquivos copiáveis. Por isso, os testes visuais foram feitos com espaços de mídia identificados. Revalidar enquadramentos e desempenho após incorporar os originais. Retratos, fotos de Yervant e vídeos não foram fornecidos. Não houve teste de reprodução de um vídeo real.

Os destinos e mensagens do WhatsApp, os links do Instagram e os endereços dos mapas foram verificados no código/navegador; não foram testadas entrega de mensagens, confirmação de consultas ou disponibilidade dos serviços externos. Nenhuma credencial é necessária para o site estático.

Não foi executado um teste com leitor de tela nem uma auditoria de conformidade clínica/jurídica. Não há domínio final, canonical ou URL pública de imagem social inventados. A versão de desenvolvimento ainda tem pendências de mídia e não está pronta para publicação.
