# Validação — refinamentos da versão de desenvolvimento

Rodada de 6 de novembro de 2026. Testes executados em Chromium headless com servidor HTTP local; não há framework, compilação ou dependências a instalar no projeto. A aplicação continua sendo um único `index.html` com estilos e JavaScript inline.

## Verificações executadas

- Bateria principal: **110 verificações automatizadas aprovadas**. Inclui documentos/links/JSON-LD, recursos locais, nomes e dados confirmados, conteúdo preservado, menu, diálogo e mensagens de WhatsApp.
- Layout em **375, 768 e 1440px**: sem rolagem horizontal. Texto ampliado a **200%** nas três larguras também sem transbordamento. O nome da marca pode quebrar de linha para preservar a leitura com texto ampliado.
- Dois painéis de galeria, quatro etapas correspondentes e um índice compartilhado. Setas, indicadores e teclas direcionais atualizam os dois painéis juntos. Verificado retorno da última para a primeira etapa e ausência de avanço automático.
- Sem JavaScript: oito posições da galeria e informações essenciais continuam disponíveis; não há controles de carrossel inoperantes. Os mapas são elementos HTML nativos e não dependem de JavaScript da página.
- Fallback sem `IntersectionObserver` ou Web Animations: conteúdo permanece visível. Com movimento reduzido, não há animações de entrada e o hero usa imagem estática.
- Foco visível, menu por teclado, Escape e retorno de foco do diálogo; contraste das combinações de texto/fundo revisado automaticamente.
- Dois mapas diretamente incorporados, com `loading="lazy"`, títulos, endereços completos e proporções reservadas; links externos de rota permanecem disponíveis. Nos testes automatizados, requisições externas foram interceptadas para isolar o site: **a renderização do serviço Google Maps não foi validada de ponta a ponta**.
- Zero exceções JavaScript e nenhum recurso local ausente nos cenários normais.

## Foto, logo e vídeo

**16 verificações de mídia aprovadas**, usando imagem e WebM sintéticos exclusivamente na memória do navegador e em arquivos temporários de teste, nunca no projeto ou ZIP:

- Foto principal imediata, `fetchpriority="high"`, enquadramento ajustável e composição de fundo nas três larguras.
- Logo ausente ou com arquivo inválido mantém identificação de pendência, sem imagem quebrada. Teste adicional com uma imagem de teste confirmou a mesma origem nos dois espaços e `object-fit: contain`. Dimensões reservadas para manter o cabeçalho e o rodapé estáveis.
- Vídeo de teste realmente decodificado, mudo, em loop, com reprodução automática e sem controles nativos. Botão próprio acessível permite pausar e retomar por teclado.
- Pausa fora da área visível; mudança para movimento reduzido remove o vídeo e preserva a foto. A preferência reduzida no carregamento inicial não requisita o vídeo.
- Fotografia sem vídeo não apresenta controle de reprodução fictício.
- Teste adicional com foto HTTP 404: aviso de pendência visível, nenhuma imagem quebrada, vídeo não requisitado e composição preservada em 375 e 1440px, sem deslocamento atribuído à falha.

Com imagem de teste carregada com atraso, a composição do hero já estava reservada antes do download. Em 375 e 1440px, suas dimensões e a posição da seção seguinte permaneceram iguais antes e depois da foto; nenhuma contribuição de deslocamento de layout foi registrada nessa troca. Isso **não é uma medição de Core Web Vitals em produção**, nem uma garantia de CLS global zero.

## Pendências e limites

A logo e as quatro fotografias de Jardim Consórcio estão visíveis na conversa, mas não foram disponibilizadas como arquivos copiáveis. Não há imagens reais incorporadas. Retratos dos profissionais, fotografias da unidade Yervant Kissajikian e vídeo institucional não foram fornecidos. Todos os espaços estão identificados; nenhuma pessoa, marca ou ambiente foi recriado.

Revisar a qualidade, o peso e os enquadramentos com as mídias reais. O teste de vídeo demonstra o funcionamento do componente, não a qualidade de um vídeo institucional ainda ausente.

WhatsApp, Instagram e rotas tiveram URLs e mensagens verificadas, sem envio de mensagens, confirmação de consultas ou teste de disponibilidade dos fornecedores. Não foi feita auditoria completa com leitor de tela ou revisão clínica/jurídica. A versão de desenvolvimento tem pendências de mídia essenciais e não está pronta para publicação.
