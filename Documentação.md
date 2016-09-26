Classe Pimaco é a classe principal onde vamos colocar todas as nossas etiquetas(tag) e responsavel por carregar todas informações dos templates.

#Entancando o objeto Pimaco
Ao estanciar o objeto Pimaco você precisa passar o template a ser utilizado, todos os templates estão na pasta template e podem ser identificados pelos códigos da própria Pimaco.
```php
<?php
$pimaco = new Pimaco('6182');
?>
```

#Carregando templates de outro lugar
Você pode ter seus próprios templates e apontar para classe o caminho como no exemplo abaixo
```php
<?php
$pimaco = new Pimaco('6182','caminho_do_template');
?>
```