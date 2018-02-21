A estratégia do futebol foi implementada durante o trainee de 2017 e está documentada no seguinte link: https://docs.google.com/document/d/1h-T8jai5X49tb4FqgrUZUI8Wh2rWw-V4odJDjTeCN0Q/edit

Após o período do Trainee, o projeto do futebol passou por uma série de mudanças. Você pode ver a sua contextualização aqui: https://docs.google.com/document/d/1dQUM0RVj6R7zUz7aLP4kn9WeiGV-Ijff7JNd5Dv5Rzo/edit

### Header 3
Última versão
A última versão da estratégia do futebol tem implementada a função do goleiro, que se move em linha reta paralelamente à linha do gol para defender a bola. Ela tem como principal aplicação o seu uso em exposições e feiras, onde as pessoas poderão jogar contra a nossa estratégia, por meio do Gazebo, batendo penalties utilizando o teclado ou joystick.
 
Visto que não conseguimos fazer com que o robô se locomovesse de forma a chegar na posição desejada com a orientação desejada, escolhemos criar uma nova função move_linha_reta para que o robô se mova somente em linha reta, o que seria suficiente para a movimentação do goleiro. Nesse sentido, as funções encontra_trajetoria, encontra_sentido, encontra_raio, encontra_velocidades e corrige_raio, todas criadas para a realização de trajetórias mais complexas, não foram utilizadas. Espera-se que seja possível o encontrar o erro nessas funções, para que o robô não se limite a andar somente em linha reta.

Foram implementadas duas estratégias para o goleiro:

encontra_posicao_goleiro: é a estratégia inicial, descrita na guia de planejamento de movimento, que define a posição desejada do goleiro de acordo com a reta que passa pela bola e pelo artilheiro adversário.

encontra_posicao_goleiro_novo: esta estratégia se apresentou mais eficiente para os penalties no Gazebo. Ela consiste apenas em movimentar o robô paralelamente á linha do gol, de forma que o y do robô seja igual ao y da bola, desde que esse y esteja dentro dos limites da linha do gol.
A estratégia utilizada atualmente nas simulações do Gazebo é a segunda, porém acredita-se que, dependedo da aplicação, a primeira também pode ser útil.

Caso a equipe volte a trabalhar com o futebol futuramente, espera-se que sejam corrigidos os erros na estratégia atual relacionados à movimentação do robô, para que ele possa fazer trajetórias mais complexas. Além disso, esperamos que se implemente mais funcionalidades para a classe Aliado, como a função do artilheiro, que chuta para o gol, e ainda um robô com função intermediária, que não corre para a bola e nem fica na área do gol, defendendo seu time dentro do seu lado do campo. 

