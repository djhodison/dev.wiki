# **O que é WekaPAR?**
A WekaPAR é uma extensão que acrescenta recursos de visualização, filtragem e análise de Regras de Associação geradas a partir da ferramenta de mineração de dados [WEKA](http://www.cs.waikato.ac.nz/ml/weka/).

Esta extensão aprimora as funcionalidades da WEKA, acrescentando recursos de visualização e análise de regras geradas, de forma integrada a ferramenta WEKA, e sem a obrigatoriedade de realizar um processo de exportação e importação dos dados. Esta extensão não modifica a forma como as regras de associação são geradas na WEKA. 

O propósito da WekaPAR é prover ao usuário da ferramenta WEKA um ambiente onde as regras mais interessantes possam ser selecionadas, dado um conjunto de parâmetros estabelecidos pelo usuário, e, ao mesmo tempo que a WekaPAR se integra a WEKA, garante a independência entre a extração de regras de associação pelo algoritmo da WEKA e o pós-processamento dos padrões obtidos.

> **Nota:** Para utilizar a extensão WekaPAR, é necessário que o usuário tenha instalado a ferramenta WEKA.
Caso ainda não possua a ferramenta WEKA, clique [aqui](http://www.cs.waikato.ac.nz/ml/weka/downloading.html) para realizar o download.

# **Como obter?**
Para obter a extensão WekaPAR, clique [aqui](https://github.com/).

> **Nota:** Não é necessário descompactar a extensão WekaPAR para efetuar o procedimento de instalação.

# **Como instalar?**
Para instalar a extensão WekaPAR na ferramenta WEKA, você pode [assistir](https://github.com/) ou ler as instruções abaixo.

> **Nota:** Em caso de dúvidas ou problemas, recomendamos o acesso à página do [gerenciador de pacotes](http://weka.wikispaces.com/How+do+I+use+the+package+manager%3F) disponibilizada pela WEKA.

## **Manual de Instalação:**
> * Abra a ferramenta WEKA, clique em 'Tools' e depois em 'Package manager'.
> * Clique em 'File/URL' no canto superior direito.
> * Clique em 'Browse', localize e selecione a extensão WekaPAR. Em seguida, clique em 'OK'.
> * Você deverá visualizar um aviso alertando a necessidade de reiniciar a ferramenta WEKA. 
> * Após reiniciar a ferramenta WEKA, clique em 'Explorer'.
> * Você deverá visualizar uma nova aba chamada 'Postprocess associations'.
> * Parabéns! Você instalou a extensão WekaPAR com sucesso.

# **Como utilizar?**
Para utilizar a extensão WekaPAR, você pode [assistir](https://github.com/) ou ler as instruções abaixo.

## **Manual de Utilização:**
> ![plugin](https://lh3.googleusercontent.com/xyV6s6YatAOh7KKzTCA-BgPjezXc7MEoGfP8oMLheFAMsebusCSeMUxV0FkpS0ktsmlRKtQC6KqQTMze8YxiB0FK_h_a2f9Ut3lUF6u0xN1CerTNTN8pxW-NaDS0Tcn0nyy_eJVLEGdrt4CfrN0-RmrP5WULAskHMToRJy1Riw5tMnkKO6CRcitZABi7-fAl6ybcJ6geY9YfQIZNSVxdQ82piwu-P1M2DdbRFSftw7cERjZnEDCeek4tmXH-_m4Bfnx1kFq9APf0e7YwTrgIJ09N5Cx7iM7o-HAQYkKURqbsIKoMX3hAwyx1fMTEreDHlPYJ_0NkGw0Xd9l1GMTIzyB9HiQpQvC4NI6TRdJaDn9Kv2EAD19-Noow7jNjxfC-vBpnEWoc-KOOOHYfeVFmgI3flCv1e8MAKCzTEbLNjV10RJRaB6lBlbOrljv3HSd06BeCJgSFZr5BcdNF1vwQaQKS6UhDr8Vgpi4w1pI2ksUihlEYzTzWK8neLOSOJk0y201Cdq19w47APmgVeFVmOrJtb_QPt6fIjx3qUnl1V4XBEjj2xmJ_8_2FJNjj1e_V3ntuFh-ggKyqINRQy9ekA3ZfxQUyv8Wgyo6dzGmg2HziKlM=w1016-h452-no)
> * Obtenha regras de associação normalmente, através da aba 'Associate'. Para obter instruções mais detalhadas sobre procedimentos anteriores a este, recomendamos assistir nosso [vídeo](https://github.com/) contendo instruções detalhadas.
> * Marque a opção 'Store output for visualization' e clique em 'Start' para obter as regras de associação.
> * Em 'Result list', abra o menu de contexto, clicando com o botão direito do mouse, sobre o item desejado.
> * Selecone 'Plugins' e depois 'View in postprocess tab'.

> ### Na aba **'Postprocess associations'** você irá encontrar:
![aba](https://lh3.googleusercontent.com/6TTX448ng8QKACuIAMIiZBDDU9FKCrQDtsWITbT3VegppbdJLa9E00-4GWA8Br8ZDMQPG6lX23yaaClLJRtwHGWxs433aDCDpGziadLz-lYeuAdcwGSQbBQZml9UqxVRvV5nk9GJqS1e1Lt9ka1lKcfyy2x_f-QxGjbAjDWxQZQM9gTew3ltvwfvtAEazOoOYxjMznvflN0uAHXgyaWEp_60wubGrETizLuyTmnhPDvpe-yrz4r79ZoKBY3hNvstuEPxbdc5sDXXkK85sYmk8p5J-F_ekl6N98OQsAvrNQmBYQA_Q8I4_Bd1WjUQe5FBNUKHKIWtAVkWLc4t4aOo3DTCGUm1iklYoDcYV6Vs1pJuyeckGUYEAwaMsr2LBiFdVaAIi8CXjBG0QUgUY6hlWYh3FgMW_wiqi2RL2VoM0Cku1fqM1cq2TDq14cwl4KZxmMOStK299Wvtq8sjhesj9DUJwdpIS6WIuFIkPBeB-ReNhJMrIDygU9mHTgmAOuNRsuAT0CZHSOECnNZ0dLemY7naXFwiP6klLWBkqpsvqEn8GnT9zUUdjRwwwaeKnRx-3UdD8tlPFCVp2j42kY-P019Qh7JVms603uPX-BBvxgUCke0=w1019-h422-no)
> * **1) Command bar:** Contém opções para salvar as regras apresentadas em arquivo, abrir novamente o conjunto de regras e exportá-lo no formato CSV. No entanto, esta funcionalidade limita-se a etapa de pós-processamento. Caso exista a necessidade de refazer atividades relacionadas a outras etapas, como a seleção de dados, o algoritmo deverá ser executado novamente para gerar novas regras.
> * **2) Filter for rules:** Contém opções de filtros para serem aplicados nas regras por meio da seleção de atributos e rótulos.
> * **3) Minimun values for metrics:** Contém filtros para selecionar regras, com base em valores mínimos estabelecidos, para as medidas de interesse.
> * **4) Rules:** Tabela para exibição das regras obtidas. Cada regra é exibida em uma linha contendo, além de seu antecedente e consequente, as medidas de interesse.
> * **5) Status:** Permite que o usuário seja informado sobre o que está sendo executado pela extensão.

# **Qual a compatibilidade?**
A extensão WekaPAR funciona a partir da versão 3.7.8 da ferramenta WEKA. Entretanto, aconselhamos que os usuários estejam com a ferramenta WEKA em sua versão 3.8.0 ou superior.

Até a versão 3.7.13 existia um bug que, em alguns casos, poderia gerar valores ligeiramente diferentes para as medidas de interesse, quando comparados com a saída original. Este problema foi [reportado](http://weka.8497.n7.nabble.com/Getting-different-metric-s-values-when-implementing-AssociationRuleVisualizePlugin-td35547.html) na lista de usuários da WEKA e foi corrigido, mas essa correção foi [disponibilizada](https://svn.cms.waikato.ac.nz/svn/weka/branches/stable-3-8/wekadocs/changelogs/CHANGELOG-3-8-0) apenas na versão 3.8.0. 

Portanto, esta é a versão na qual o plugin pode ser utilizado sem o bug.

# **Como contribuir com a WekaPAR?**
Você pode contribuir com a extensão WekaPAR das seguintes formas:



> **Nota:** Recomendamos a consulta ao [manual](https://sourceforge.net/projects/weka/files/documentation/3.8.x/WekaManual-3-8-0.pdf/download?use_mirror=ufpr&download=) e ao [Wiki](http://weka.wikispaces.com/) da ferramenta WEKA para informações sobre o desenvolvimento de extensões.

# **Estou com problemas ou dúvidas. O que devo fazer?**




