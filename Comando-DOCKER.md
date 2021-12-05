* Remover Imagens
Comando para ver a lista de imagens:
<pre><code>$ docker images –a</code></pre>
Comando para remover uma imagem:
<pre><code>$ docker image rmi <image_id></code></pre>
Imagen s Pendentes:
<pre><code>$ docker images –f dangling=true</code></pre>
Para deletar ou remover as imagens pendentes, use:
<pre><code>$ docker images purge</code></pre>
Exemplo:
<pre><code>docker container run -it --rm --name meu_python python bash</code></pre>
DOCKER RUN
<pre><code>docker container run -it --rm -p 80:8080 python</code></pre> 
* Remover Container
Comando para ver a lista de container:
<pre><code>$ docker container -a</code></pre>
Para remover um único container, use o comando abaixo:
<pre><code>$ docker container rm <container ID></code></pre>
Remover Container Enquanto Sai de uma Aplicação:
<pre><code>$ docker run –-rm <container_name></code></pre>

* Remover Volumes
Lista Volumes:
<pre><code>$ docker volume ls</code></pre>
Remover volumes:
<pre><code>$ docker volume rm <volume_name> <volume_name></code></pre>
Remover Volumes e Conteiners:
<pre><code>$ docker rm -v <container_name></code></pre>
Mapeando Volumes
<pre><code>docker container run -it --rm -v "host:container" python</code></pre>

Verificando a lista de containers:

Parâmetro	Explicação
-a	Lista todos os containers, inclusive os desligados
-l	Lista os últimos containers, inclusive os desligados
-n	Lista os últimos N containers, inclusive os desligados
-q	Lista apenas os ids dos containers, ótimo para utilização em scripts


