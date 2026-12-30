# 🦇 HK Manager

## Gerenciador de arquivos, editor de APK e caixa de ferramentas Android

O **HK Manager** é um aplicativo Android original, em português, com visual preto, vermelho escuro e dourado, feito para quem quer controlar os arquivos e aplicativos do celular sem ficar preso a um gerenciador básico.

Ele junta, em um só app:

- gerenciador de arquivos em painel duplo;
- visualização e edição de APK, ZIP e outros compactados;
- ferramentas de dex/smali, XML binário e `resources.arsc`;
- gerenciamento avançado de aplicativos;
- aplicativos em segundo plano com processos, serviços, memória e tempo reais;
- player de áudio e vídeo com PiP, notificação e widget;
- galeria premium;
- terminal, root e Shizuku;
- rede local e remota;
- editores de texto, imagem, áudio, SQLite e save de jogo;
- bloqueador de anúncios por DNS privado;
- atualização pelo canal oficial no GitHub.

**Feito por Lord Hk.** Sem anúncios dentro do HK Manager.

> Canal oficial: **LordHkx/hk-manager**  
> Baixe sempre o arquivo `hk-manager-vNN.apk` anexado à release. Não baixe o “Source code” achando que é o aplicativo.

---

## 🆕 Novidade da v77 — congelamento automático

Ao desligar a tela, o HK Manager congela os apps da lista
própria via Shizuku/root, com atraso escolhido na cara
(Imediato, 30 segundos, 1 minuto ou 5 minutos), cancelamento
ao desbloquear antes, exceção enquanto carrega e registro da
última rodada. A migração do IceBox usa os apps congelados
agora como lista, com escolha de substituir ou somar.
Protegidos (HK, Shizuku, lançador, teclado, telefone/SMS
padrão, SystemUI, Configurações e instalador) nunca
congelam automaticamente. Descongelar na mão um app da lista
pergunta se ele sai da lista ou fica para congelar de novo.
O serviço mostra notificação permanente discreta porque o
Android exige e tenta religar após reiniciar se a função
estava ligada, dentro dos limites do Android/HyperOS
declarados na tela.

## Novidade da v76 — descongelar completo

Descongelar confere o pacote, a tela inicial do app e a
suspensão do sistema, liberando a tela principal bloqueada
por ajuste e tentando dessuspender, sempre relendo o estado
real antes de afirmar sucesso. Se o ícone continuar
bloqueado ou o app seguir suspenso, a mensagem diz isso na
cara. Detalhes do app ganhou o Diagnóstico do ícone com os
selos Estado do app, Ícone na tela inicial e Suspenso pelo
sistema, relidos na hora. A lista de apps também é relida ao
voltar ao Gerenciador ou retomar o HK com ele aberto, sem
estado velho de cache.

## 🆕 Novidade da v75 — desafio visual (todas as telas)

A reconstrução visual seguindo as imagens de layout
aprovadas chegou a todas as telas que faltavam depois do
lote piloto: Analisador, Ajuda, Terminal, cadastro de
servidor, Edição rápida, editores, Logcat, Duplicados,
SQLite, dex/smali, servidores, Comparar, XML/recursos,
Keystores, Plugins, ferramentas de texto, Backup, gerência
remota, documentos, permissões, QR/cor, cortar áudio,
informações técnicas/de vídeo/do áudio, usos do dex,
reparar dex/PDF, diagnóstico, TAR/7z, fonte smali,
Gerenciador de apps, diálogos, Propriedades, Player,
Galeria e Aplicativos em segundo plano — além de
Detalhes/Gerenciar, AppOps, componentes, Wi-Fi, bloqueador
de anúncios, editor de save, Instalar APK, Abrir com HK
Manager, menus e estados vazios/de erro no mesmo sistema:
cartão próprio em gradiente com borda dourada, morcego
dourado real, fonte serifada embutida e filetes
ornamentais. Widget intocado e nenhuma função mudou de
lugar.

## Novidade da v74 — desafio visual (lote piloto)

Reconstrução visual seguindo as imagens de layout aprovadas,
começando por Início, Arquivos e resultados, Ferramentas e
gaveta, Dentro do APK/ZIP, Informações do APK e
Configurações: fonte serifada embutida, morcego dourado como
imagem real, fundo preto com vinheta vermelha, cartões em
gradiente com borda dourada e arquivo em cartão próprio na
lista. As outras telas herdam o sistema visual e entram nos
próximos lotes. Nenhuma função mudou de lugar.

## 📥 Instalação e atualização

1. Abra a release mais recente no GitHub.
2. Baixe o arquivo `hk-manager-vNN.apk` em **Assets**.
3. Instale normalmente. Se o Android pedir, permita instalar aplicativos desconhecidos para o navegador ou gerenciador usado no download.

> ⚠️ **Aviso do Android ao instalar:** como o HK Manager é baixado fora da Play Store e usa permissões poderosas, o Play Protect pode mostrar “pode ser nocivo/perigoso”. É o aviso padrão para aplicativo fora da loja. Baixando do canal oficial **LordHkx/hk-manager**, toque em **Mais detalhes → Instalar mesmo assim**.

4. Nas versões seguintes, instale por cima: a assinatura é a mesma, então não precisa desinstalar nem perder as configurações.

A partir da **v69**, o próprio HK Manager verifica atualização no canal oficial:

- botão **Verificar atualização** no Início e em **Configurações → Atualização do HK Manager**;
- selo **ATUALIZAÇÃO DISPONÍVEL** ou **VOCÊ ESTÁ NA MAIS RECENTE**;
- aviso direto em toda abertura quando tiver atualização, com opção para desligar;
- download somente do APK oficial da release;
- conferência de pacote, versão maior e assinatura igual antes de instalar;
- nunca instala sozinho e nunca faz downgrade.

---

## 🗂️ Arquivos sem enrolação

- Painel duplo para copiar e mover entre pastas.
- Busca, seleção múltipla, favoritos e atalhos.
- Criar, renomear, duplicar, apagar com confirmação e renomear em lote.
- Propriedades, tamanho, data, permissões e caminho completo.
- Compartilhar arquivo, vários arquivos ou pasta como ZIP temporário.
- Abrir com outro aplicativo e aparecer no seletor **Abrir de** do Android.
- Miniaturas rápidas com cache para imagem, vídeo e ícone de APK.
- Analisador de espaço com categorias, maiores pastas e maiores arquivos.
- Localizar duplicados, comparar arquivos, calcular hash e criptografar arquivos.
- Voltar para a mesma tela, rolagem, busca e aba depois de abrir ou concluir uma ação.
- Acesso a pastas restritas com root ou Shizuku, quando o usuário ativa um deles.

---

## 📦 APK, ZIP e compactados por dentro

- Abrir APK e ZIP sem extrair tudo primeiro.
- Ver conteúdo agrupado por pasta, buscar entrada e conferir tamanho.
- Extrair, substituir, adicionar e remover arquivos.
- Recompilar pasta extraída e gerar novo APK assinado.
- Assinar APK com chave própria e conferir informações da assinatura.
- Instalar APK sozinho, vários APKs e pacotes split como `.apks`, `.xapk` e `.xapkm`.
- Extrair APK de aplicativo já instalado.
- Edição rápida de nome, versão, pacote e imagem/ícone do APK.
- Funções de APK como clonar, otimizar e redividir dex, dentro dos limites técnicos de cada arquivo.
- ZIP com senha, ZIP64, TAR, TAR.GZ, TAR.BZ2, TAR.XZ, 7z e outros formatos suportados.
- Proteção contra arquivos compactados abusivos e caminhos perigosos na extração.

> APK editado e assinado com outra chave não atualiza por cima do aplicativo original com assinatura diferente. O HK Manager avisa isso antes de instalar.

---

## 🧩 Dex, smali, XML e recursos

- Listar classes de um dex.
- Desmontar e remontar smali.
- Editar smali e gerar APK editado assinado.
- Buscar classe, método, campo e texto.
- Navegar para declaração e encontrar usos.
- Comparar dex e `resources.arsc`.
- Decodificar e editar XML binário, incluindo o manifesto.
- Visualizar e editar entradas do `resources.arsc`.
- Editor estrutural de XML/ARSC com árvore, atributos e validação.
- Reparar dex em casos recuperáveis.
- Decompilador Java somente para leitura nos aparelhos suportados.
- Ler bibliotecas `.so` e informações técnicas do arquivo.

O HK Manager não promete derrotar proteção de aplicativo de terceiro, descriptografar conteúdo protegido ou transformar dex protegido em dex comum.

---

## 📱 Gerenciador de aplicativos de verdade

- Lista de aplicativos do usuário e do sistema com busca e contagens reais.
- Ícone real, versão, tamanho, pacote, assinatura e armazenamento.
- Extrair APK, abrir detalhes e gerenciar cada aplicativo.
- Congelar e descongelar com Shizuku ou root, conferindo o estado depois.
- Forçar parada, limpar cache, limpar dados e desinstalar com avisos claros.
- Conceder e revogar permissões que o Android realmente permite controlar.
- Classificação explícita: **VOCÊ CONTROLA**, automática, especial, do sistema e outras.
- **AppOps:** bloquear operação sem revogar a permissão. O aplicativo acha que ainda tem acesso, mas recebe vazio ou negado. Útil para Bluetooth, Wi-Fi próximo, localização, sensores e outras operações.
- **Bloquear componentes:** ativar ou bloquear telas, serviços, receivers e providers.
- Backup de aplicativo e restauração quando o acesso privilegiado permite.
- **Aplicativos em segundo plano:** resumo rodando agora/memória/sistema/usuário, selo Shizuku/root, busca, abas Usuário/Sistema/Todos e cartões com ícone real, selos **RODANDO/SERVIÇO**, memória, tempo, Detalhes e Parar.
- Parar pede confirmação, avisa aplicativo do sistema/crítico e confere a nova lista antes de dizer que parou; se o Android recriar o processo, isso é dito na cara.
- Sem Shizuku/root, mostra **uso recente** das últimas 24 horas com Acesso ao uso e botão Ajustes, sem fingir lista de processos rodando.
- Linguagem simples na tela: resultado primeiro, detalhe técnico só se a pessoa quiser ver.

Algumas ações dependem de Shizuku ou root porque o Android não entrega esse poder a um aplicativo comum.

---

## 🌐 Wi-Fi, internet por app e anúncios

- Ligar e desligar o Wi-Fi do aparelho via Shizuku/root, conferindo o estado real.
- Bloquear ou liberar internet por aplicativo.
- Reaplicar bloqueios depois de reiniciar, porque o Android apaga essa regra ao reiniciar.
- **Bloqueador de anúncios por DNS privado**, sem VPN falsa:
  - AdGuard DNS e DNS4EU sem anúncios;
  - Quad9 identificado na cara como **NÃO BLOQUEIA ANÚNCIO**, pois ele é voltado a domínios maliciosos;
  - provedor personalizado validado;
  - pré-teste antes de ligar;
  - vigia de conexão com reversão automática se a rede cair;
  - voltar ao DNS automático com um toque.

O bloqueador depende do provedor. Anúncio servido pelo mesmo domínio do conteúdo ou dentro da conexão cifrada de um aplicativo pode continuar aparecendo.

---

## 🎧 Player, galeria e widget

### Player premium

- Áudio e vídeo no próprio HK Manager.
- Capa real do áudio ou arte do castelo com onda do áudio.
- Título, artista, álbum, formato, qualidade, duração e tamanho reais.
- Anterior, voltar 10 segundos, tocar/pausar, avançar 10 segundos e próximo.
- Toque duplo para avançar ou voltar 10 segundos.
- Velocidade, repetição, fila e informações da mídia.
- Vídeo limpo, tela cheia, girar e janela flutuante PiP.
- Notificação com controles na cortina.
- Comportamento configurável ao voltar, sair do aplicativo ou fechar nos recentes.

### Galeria premium

- Foto grande com borda dourada, setas e contador.
- Nome, tamanho e selo do formato real.
- Arrastar para trocar de imagem, pinça e toque duplo para zoom.
- Toque para esconder as barras e ver a foto maior.
- Ações rápidas: editar, informações, compartilhar e apagar.
- Dentro de ZIP/APK, ações honestas de extrair ou substituir, sem botão falso.

### Widget

- Widget do player na tela inicial com capa, título, progresso e controles.
- Visual próprio preto, vermelho e dourado, com o morcego do HK Manager.

---

## ✏️ Editores e visualizadores

- Editor de texto com linha/coluna, busca e salvar sempre visível.
- Editor hexadecimal legível e gravável.
- Editor de imagem com filtros e ajustes.
- Cortar áudio MP3/WAV.
- SQLite: ver tabelas, consultar e editar com cuidado e backup.
- PDF com zoom e busca de texto quando o PDF tem texto.
- EPUB, documentos Office em leitura simplificada e Markdown.
- Informações premium de áudio e vídeo.
- Ferramentas de JSON, XML, Base64, URL, unidades e QR.
- Leitor de QR pela câmera e seletor de cor.
- Keystores: criar, importar e usar chave própria para assinar APK.

---

## 🎮 Editor de save Ren'Py

- Abre save Ren'Py e mostra a árvore completa.
- Dicionários, listas, tuplas, conjuntos e objetos em vários níveis.
- Busca por nome, caminho e valor.
- Edita valores, chaves e itens; adiciona e remove com confirmação.
- Gera cópia editada e backup, mantendo o save original intacto.
- Não executa código do save.

Mudar a estrutura de um save pode fazer o jogo recusar o arquivo; por isso a cópia e o backup são importantes.

---

## 🖥️ Terminal, root e Shizuku

- Terminal normal, root e Shizuku.
- Comandos com interrupção, limite de saída e mensagens legíveis.
- Logcat com filtros, cores por nível, pausa e salvamento.
- Informações do aparelho.
- Registro de erros para copiar e enviar ao Lord Hk.
- Modo seguro para contornar problema de miniatura ou player.
- Instalação via Shizuku/root com preparação segura do arquivo e conferência depois.

---

## ☁️ Rede e servidores

- FTP, FTPS, SFTP, SMB e WebDAV.
- Servidores salvos com credenciais protegidas no aparelho.
- Baixar de URL com retomada quando o servidor permite.
- Gerência remota pela rede Wi-Fi local, com código de 8 dígitos e trava contra tentativas erradas.
- Teste de conexão e mensagens explícitas de erro.

Serviços de rede dependem do servidor ou computador do outro lado estar configurado e acessível.

---

## 🦇 Visual e facilidade de uso

- Tema preto/vermelho/dourado, claro, escuro ou seguindo o sistema.
- Morcego dourado e marca **HK Manager — Feito por Lord Hk** pelo aplicativo.
- Ícones próprios, divisões e cartões premium.
- Interface responsiva para telas menores e maiores.
- Opções, valores atuais, limites e consequências escritos na cara.
- Ajuda interna com busca.
- Sem botão falso: quando algo não pode ser feito, o aplicativo explica.
- Resultado conferido depois de ação importante, sem sucesso inventado.

---

## 🔐 Segurança e privacidade

- Sem anúncios dentro do HK Manager.
- Atualização somente pelo canal oficial **LordHkx/hk-manager**.
- APK baixado é conferido por pacote, versão e assinatura antes de instalar.
- Senhas de servidores ficam protegidas no aparelho e fora do backup comum de configurações.
- Plugins novos nascem desativados e pedem confirmação mostrando o hash do arquivo.
- Backup de configurações usa lista permitida e não exporta senha nem comando sensível.
- O aplicativo protegido denuncia cópia modificada.
- Internet é usada nas funções de rede que a pessoa liga e na verificação de atualização.

Nenhum APK é impossível de analisar, mas a proteção dificulta adulteração e ajuda a reconhecer a cópia original.

---

## 📱 Requisitos

- Android 7.0 ou mais recente.
- Algumas funções funcionam sem root e sem Shizuku.
- Congelar, AppOps, componentes, internet por app, Wi-Fi, pastas restritas e a lista real de segundo plano podem exigir Shizuku ou root.
- Sem Shizuku/root, segundo plano usa a permissão especial **Acesso ao uso** para mostrar uso recente.
- Instalar APK pode exigir permitir **Instalar apps desconhecidos** para o HK Manager.

---

# 🧾 Histórico das versões

## v77 — Congelamento automático

Congelamento automático próprio ao desligar a tela, com lista persistida, migração dos apps congelados agora, atraso de 0s/30s/1min/5min, cancelamento ao desbloquear antes, exceção enquanto carrega, protegidos que nunca congelam sozinhos e escolha explícita ao descongelar app da lista.

## v76 — Descongelar completo e diagnóstico do ícone

Descongelar confere pacote, tela inicial e suspensão do sistema, relendo o estado real antes de afirmar sucesso; Detalhes do app ganhou o Diagnóstico do ícone com três selos relidos na hora.

## v75 — Desafio visual em todas as telas

Reconstrução visual seguindo os layouts aprovados em todas as telas que faltavam, no mesmo sistema de cartões em gradiente com borda dourada, morcego dourado real e fonte serifada embutida, sem mudar função de lugar.

## v74 — Desafio visual, lote piloto

Reconstrução visual seguindo os layouts aprovados em Início, Arquivos, Ferramentas e gaveta, Dentro do APK/ZIP, Informações do APK e Configurações.

## v73 — Aviso de atualização rápido

Verificação automática imediata ao abrir, sem a espera artificial de 3 segundos, em segundo plano e sem travar a tela; timeout curto de rede, diálogo assim que a resposta chega e aviso guardado se o app sair da frente antes da resposta.

## v72 — Aplicativos em segundo plano

Tela aprovada com resumo, selo Shizuku/root, busca, abas e cartões de processos/serviços reais, memória, tempo, Detalhes e Parar conferido; sem acesso privilegiado, uso recente honesto com Acesso ao uso.

## v71 — Verificação de atualização corrigida

Leitura da resposta real do GitHub corrigida (asset com objeto aninhado), digest SHA-256 conferido no download e falha automática ao abrir silenciosa; erro só na verificação manual.

## v70 — Atualização direta ao abrir

Verificação automática em toda abertura, sem limite de um dia, com trava apenas contra repetição na mesma sessão e opção para desligar.

## v69 — Atualização oficial e descrição completa

Botão de atualização no Início e nas Configurações, aviso ao abrir configurável, download do APK oficial com conferência de assinatura e descrição completa do aplicativo e das versões.

## v68 — Galeria premium

Galeria no padrão premium, com morcego, cartão de informações, selo do formato, ações rápidas e voltar para a lista de origem.

## v67 — Player premium

Player de áudio no padrão das Informações, capa ou onda do áudio, dados reais, controles completos e vídeo limpo com PiP.

## v66 — Lista, analisador e propriedades premium

Resultados em cartões, ícones nas seções do analisador, detalhes em grade e botões de ação com ícone.

## v65 — Diálogos premium

Formulários, resultados e progresso com morcego, divisão, ícones e botões explícitos em todo o aplicativo.

## v64 — Morcego e voltar ao mesmo local

Morcego dourado onde faltava e navegação de volta preservando tela, rolagem, busca e aba.

## v63 — Auditoria de segurança e honestidade

Correções em backup, plugins, senhas, compactados, DNS, terminal, logcat, gerência remota, SQLite e outros pontos auditados.

## v62 — Provedores explicados na cara

Descrição e selo visíveis em cada provedor de DNS, incluindo o aviso de que o Quad9 não bloqueia anúncio.

## v61 — Vigia de rede

Remoção do provedor encerrado, pré-teste de DNS e reversão automática se a conexão cair.

## v60 — Bloqueador de anúncios

Bloqueador por DNS privado do Android, com provedores explícitos e voltar ao automático.

## v59 — Pós-ação fica onde estava

Correção de rolagem após ações e do bloqueio de Bluetooth no AppOps.

## v58 — AppOps e componentes

Bloquear operações sem revogar permissão e ativar ou bloquear componentes de aplicativos.

## v57 — Navegação de volta

Voltar para a tela e posição de origem em Ferramentas, Configurações e outras áreas.

## v56 — Informações do áudio premium

Capa ou onda do áudio, dados da faixa, qualidade, caminho e ações fixas.

## v55 — Editor de save completo

Árvore inteira do save Ren'Py, busca, edição em qualquer nível e cópia conferida.

## v54 — Configurações e vídeo premium

Configurações organizadas com ícones e selos; informações de vídeo no padrão premium.

## v53 — Editor de save Ren'Py

Primeira versão do editor de save e correção de fechamento no editor hexadecimal.

## v52 — Internet por aplicativo

Bloquear ou liberar internet de cada aplicativo e reaplicar após reiniciar.

## v51 — Wi-Fi liga e desliga

Controle do Wi-Fi via Shizuku/root com estado real e confirmação.

## v50 — Instalação pelo Shizuku corrigida

Preparação segura do APK, selo de atualização/reinstalação/assinatura e conferência depois de instalar.

## v49 — Permissões de verdade

Conceder e revogar somente onde o Android permite, com classificação explícita e conferência.

## v48 — Detalhes e gerenciamento premium

Telas de detalhes/gerenciar refeitas e linguagem simples para ações em aplicativos.

## v47 — Congelar corrigido

Congelar e descongelar pelo método que o Shizuku realmente pode executar, com estado conferido.

## v46 — Compartilhar e abrir com

Compartilhar arquivos, abrir com HK Manager, prioridade escolhida pelo usuário e aparecer em **Abrir de**.

## v45 — Widget sem erro de espaço

Correção da grade do widget para colocar na tela inicial sem recusar espaço.

## v44 — Moldura do widget

Tentativa de deixar a moldura do widget mais rente ao cartão.

## v43 — Gerenciador de aplicativos premium

Resumo, abas, cartões, ícone real, selos e ações rápidas.

## v42 — Velocidade

Lista de aplicativos, ícones, busca e `Android/data` mais rápidos e progressivos.

## v41 — Varredura premium

Editor estrutural, diagnóstico, compactados, fonte/smali, registros e outras telas no padrão premium.

## v40 — Mais telas premium

Cortar áudio, informações técnicas, usos do dex, reparar dex e PDF.

## v39 — Rede, documentos e permissões premium

Gerência remota, documentos, permissões do aplicativo, QR e cor.

## v38 — Keystores, plugins e backup premium

Telas de chaves, plugins, ferramentas de texto e backup refeitas.

## v37 — Rede, comparação e editores premium

Servidores, comparar, XML/recursos e editor hexadecimal.

## v36 — Imagem, duplicados, SQLite e dex premium

Quatro áreas importantes ganharam layout completo.

## v35 — Dentro do APK/ZIP premium

Resumo, busca, ações, conteúdo agrupado e selo de assinatura.

## v34 — Botão Gerar sempre visível

Correção da barra de ação e layouts de dentro do APK, editor, aplicativos e logcat.

## v33 — Edição rápida e imagem do APK

Trocar imagem do APK com qualidade, selo de assinatura e versão automática correta.

## v32 — Ajuda, informações, terminal e rede premium

Ajuda com busca, informações em cartões, terminal organizado e cadastro de servidor explicado.

## v31 — Ponte de fluxo Shizuku/root

Cópia entre pasta restrita e pasta comum usando fluxo, para contornar limite de escrita do shell.

## v30 — Cópia Shizuku/root honesta

Contagem real, erro verdadeiro e mover somente apagando a origem após sucesso total.

## v29 — Mais ferramentas avançadas

Decompilador Java, assinatura v2+v3, ZIP64, hex gravável, reparar dex, split conjunto, SMB, QR por câmera e busca em PDF.

## v28 — Analisador de espaço rápido

Layout aprovado, análise progressiva, categorias e maiores itens.

## v27 — Diálogos organizados e marca do HK

Menus com seções e ícones; crédito somente do Lord Hk.

## v26 — Proteção do APK

Ofuscação, anti-adulteração e widget recortado no tamanho aprovado.

## v25 — SFTP, FTPS, dex e editor estrutural

Rede segura, navegação/comparação no dex e edição estrutural de XML/ARSC.

## v24 — Widget encurtado

Widget com fundo menor, sem esticar a capa.

## v23 — Bordas do widget menores

Ajuste visual do widget.

## v22 — Widget premium

Capa maior, fundo tingido, controles grandes e progresso dourado.

## v21 — PiP e widget

Janela flutuante, widget do player e comportamento configurável ao sair.

## v20 — Notificação do player

Canal e permissão corrigidos para a notificação aparecer de verdade.

## v19 — Galeria limpa e notificação

Galeria mais limpa, posição da lista preservada e confirmação ao apagar.

## v18 — Player limpo

Pause central, toque duplo de 10 segundos e menu organizado.

## v17 — Player corrigido

Correção do fechamento ao abrir vídeo.

## v16 — Varredura e menus

Correções de menus, blindagem geral e player com tela cheia/girar.

## v15 — Responsivo

Interface que escala conforme a largura da tela e o tamanho escolhido.

## v14 — Mesma pegada visual

Sistema visual aplicado ao aplicativo todo e ícones próprios.

## v13 — Layout completo

Tela inicial e gaveta reproduzindo o layout aprovado, com dados reais do celular.

## v12 — Gaveta e tela inicial

Nova entrada do aplicativo, armazenamento, ferramentas rápidas e favoritos.

## v11 — Rede, documentos e ferramentas

WebDAV, download de URL, gerenciador de aplicativos, backup, logcat, EPUB, Office, QR, keystores e corte de áudio.

## v10 — Ferramentas de arquivo

Renomear em lote, busca recursiva, hash, comparar, espaço, duplicados, criptografia, SQLite editável e PDF.

## v9 — Rede local e proteção contra fechamento

Gerência remota, FTP, seletor de cor, plugins, backup de configurações e modo seguro.

## v8 — Extrair APK e player

Extrair aplicativo instalado, Media3, editor de imagem, funções de APK, split e tema claro.

## v7 — Root, Shizuku e terminal

Gaveta, configurações persistidas, root real, Shizuku oficial e terminal.

## v6 — Miniaturas e galeria

Miniaturas assíncronas, AVIF/HEIC e galeria com arrastar/zoom.

## v5 — Editar manifesto e recursos

XML binário e `resources.arsc` editáveis, ELF, SQLite leitura, TAR e pacotes split.

## v4 — Dex e smali

Classes, smali editável, busca no dex e APK editado assinado.

## v3 — Assinar e recompilar

Assinatura própria, recompilar pasta, substituir arquivo, XML binário e recursos.

## v2 — Painel duplo

Dois painéis, seleção múltipla, copiar/mover entre painéis e criar ZIP.

## v1 — Primeira versão

Arquivos, busca, editor de texto/hex, APK/ZIP por dentro, instalar, extrair, propriedades e ajuda.

---

# 🚀 Notas da release v69

## HK Manager v69 — Atualização pelo canal oficial

A v69 traz o botão de atualização que faltava e a descrição completa do HK Manager.

### Novidades

- **Verificar atualização** no Início e em Configurações.
- Consulta ao canal oficial **LordHkx/hk-manager** no GitHub.
- Selo **ATUALIZAÇÃO DISPONÍVEL** ou **VOCÊ ESTÁ NA MAIS RECENTE**.
- Aviso imediato ao abrir quando tiver atualização, sem espera artificial, com opção para desligar.
- Download somente do APK oficial anexado à release.
- Conferência de pacote, versão maior e assinatura igual antes de instalar.
- Nunca instala sozinho e nunca faz downgrade.
- Descrição completa agrupada por função, com histórico resumido da v1 à v71.

### Como atualizar

Quem já usa a v68 pode baixar o `hk-manager-v69.apk` desta release e instalar por cima. A partir desta versão, as próximas podem ser verificadas dentro do próprio HK Manager.

**Feito por Lord Hk.** 🦇

---

# 🚀 Notas da release v70

## HK Manager v70 — Atualização direta ao abrir

A v70 remove o limite de uma verificação automática por dia.

### Novidades

- Com **Avisar atualização ao abrir** ligado, o HK Manager consulta o canal oficial **em toda abertura**.
- Se houver versão maior, o aviso aparece direto, sem esperar um dia.
- Na mesma sessão, ele não repete a verificação automática nem empilha o mesmo diálogo.
- A opção pode ser desligada em **Configurações → Avisar atualização ao abrir**.
- **Verificar atualização** manual continua disponível a qualquer momento.
- Download somente do APK oficial, com conferência de pacote, versão maior e assinatura igual antes de instalar.
- Nunca instala sozinho e nunca faz downgrade.

### Como atualizar

Quem já usa a v69 pode baixar o `hk-manager-v70.apk` desta release e instalar por cima. A partir desta versão, as próximas são verificadas direto em toda abertura, se a opção estiver ligada.

**Feito por Lord Hk.** 🦇



---

# 🚀 Notas da release v71

## HK Manager v71 — Verificação de atualização corrigida

A v71 corrige a verificação de atualização pelo canal oficial.

### Novidades

- O APK oficial publicado no GitHub agora é reconhecido de verdade: a resposta real da API traz objeto aninhado no asset e o leitor antigo falhava.
- Nome, tamanho e digest SHA-256 do asset são conferidos no download, além de pacote, versão maior e assinatura igual.
- Se a verificação automática ao abrir falhar, ela fica silenciosa, sem diálogo de erro.
- Erro só aparece na verificação manual, em **Verificar atualização**.
- Igual ou menor: **VOCÊ ESTÁ NA MAIS RECENTE**. Maior: **ATUALIZAÇÃO DISPONÍVEL**. Nunca instala sozinho nem versão menor.
- Descrição completa agrupada por função, com histórico resumido da v1 à v71.

### Como atualizar

Quem já usa a v70 pode baixar o `hk-manager-v71.apk` desta release e instalar por cima.

**Feito por Lord Hk.** 🦇

---

# 🚀 Notas da release v72

## HK Manager v72 — Aplicativos em segundo plano

A v72 traz a tela de aplicativos em segundo plano no layout aprovado.

### Novidades

- Acesso em **Ferramentas → Segundo plano**, na gaveta e no cartão dentro do Gerenciador de apps.
- Resumo **Rodando agora / Memória / Sistema / Usuário** com números reais.
- Selo **Shizuku/root conectado**, busca por nome ou pacote e abas **Usuário / Sistema / Todos**.
- Cartões com ícone real, nome, pacote, selos **RODANDO/SERVIÇO**, memória, tempo de processo, **Detalhes** e **Parar**.
- Com Shizuku/root, processos e serviços reais do Android; memória PSS quando o Android entrega, RSS como reserva.
- Parar pede confirmação, avisa aplicativo do sistema/crítico e só confirma depois de reler a lista. Se o processo voltar, a tela avisa.
- Sem Shizuku/root, mostra **uso recente** das últimas 24 horas com a permissão **Acesso ao uso**, selo **USO RECENTE** e botão **Ajustes**, sem fingir quem está rodando.
- Voltar, Detalhes e pós-ação preservam origem, rolagem, busca e aba.
- Descrição completa agrupada por função, com histórico resumido da v1 à v72.

> ⚠️ **Aviso do Android ao instalar:** como o HK Manager é baixado fora da Play Store e usa permissões poderosas, o Play Protect pode mostrar “pode ser nocivo/perigoso”. É o aviso padrão para aplicativo fora da loja. Baixando do canal oficial **LordHkx/hk-manager**, toque em **Mais detalhes → Instalar mesmo assim**.

### Baixar

Baixe o arquivo **hk-manager-v72.apk** nos Assets abaixo. Não baixe o **Source code** achando que é o aplicativo.

### Como atualizar

Quem já usa a v71 pode baixar o `hk-manager-v72.apk` desta release e instalar por cima, sem desinstalar.

**Feito por Lord Hk.** 🦇


---

# 🚀 Notas da release v73

## HK Manager v73 — Aviso de atualização rápido

A v73 deixa o aviso automático de atualização rápido de verdade.

### Novidades

- Removida a espera artificial de **3 segundos** antes de verificar.
- A consulta ao canal oficial começa **imediatamente ao abrir**, em segundo plano e sem travar a tela.
- Timeout curto na verificação automática: **4 segundos** para conectar e **6 segundos** para ler. Na manual, **8/12 segundos**.
- O diálogo **ATUALIZAÇÃO DISPONÍVEL** aparece assim que a resposta chega.
- Se o aplicativo sair da frente ou estiver em janela flutuante antes da resposta, o aviso fica guardado e aparece ao voltar, sem repetir a consulta na mesma sessão.
- Falha automática continua silenciosa; erro só aparece em **Verificar atualização**.
- Descrição completa agrupada por função, com histórico resumido da v1 à v73.

> ⚠️ **Aviso do Android ao instalar:** como o HK Manager é baixado fora da Play Store e usa permissões poderosas, o Play Protect pode mostrar “pode ser nocivo/perigoso”. É o aviso padrão para aplicativo fora da loja. Baixando do canal oficial **LordHkx/hk-manager**, toque em **Mais detalhes → Instalar mesmo assim**.

### Baixar

Baixe o arquivo **hk-manager-v73.apk** nos Assets abaixo. Não baixe o **Source code** achando que é o aplicativo.

### Como atualizar

Quem já usa a v72 pode baixar o `hk-manager-v73.apk` desta release e instalar por cima, sem desinstalar.

**Feito por Lord Hk.** 🦇

---

# 🚀 Notas da release v77

## HK Manager v77 — Congelamento automático + visual novo em todas as telas

Esta atualização junta tudo que saiu depois da v73: o visual novo seguindo os layouts aprovados, o descongelar completo e o congelamento automático próprio do HK Manager.

### Novidades

- **Congelamento automático (v77):** ao desligar a tela, o HK congela os apps da lista própria via Shizuku/root, com atraso à escolha — **Imediato, 30 segundos, 1 minuto ou 5 minutos**. Desbloquear antes cancela a rodada. Tem exceção **não congelar enquanto carrega** e registro da última rodada.
- **Migração fácil:** o botão **Usar os apps congelados agora como lista** monta a lista a partir dos apps congelados no aparelho, com escolha de substituir ou somar.
- **Protegidos nunca congelam sozinhos:** HK Manager, Shizuku, lançador, teclado, telefone/SMS padrão, SystemUI, Configurações e instalador ficam fora sempre.
- **Sem surpresa ao descongelar:** descongelar na mão um app da lista pergunta se ele sai da lista ou fica para congelar de novo ao desligar a tela.
- **Descongelar completo (v76):** confere pacote, ícone na tela inicial e suspensão do sistema, relendo o estado real antes de afirmar sucesso. Detalhes do app ganhou o **Diagnóstico do ícone** com três selos.
- **Visual novo em todas as telas (v74/v75):** reconstrução seguindo os layouts aprovados — fonte serifada embutida, morcego dourado real, fundo preto com vinheta vermelha e cartões em gradiente com borda dourada. Nenhuma função mudou de lugar e o widget ficou como estava.
- Descrição completa agrupada por função, com histórico resumido da v1 à v77.

> ⚠️ **Aviso do Android ao instalar:** como o HK Manager é baixado fora da Play Store e usa permissões poderosas, o Play Protect pode mostrar “pode ser nocivo/perigoso”. É o aviso padrão para aplicativo fora da loja. Baixando do canal oficial **LordHkx/hk-manager**, toque em **Mais detalhes → Instalar mesmo assim**.

### Baixar

Baixe o arquivo **hk-manager-v77.apk** nos Assets abaixo. Não baixe o **Source code** achando que é o aplicativo.

### Como atualizar

Quem já usa a v73 (ou qualquer versão anterior com a mesma assinatura) pode baixar o `hk-manager-v77.apk` desta release e instalar por cima, sem desinstalar e sem perder as configurações. Quem está na v69 ou mais nova também recebe o aviso de atualização direto no aplicativo ao abrir.

**Feito por Lord Hk.** 🦇
