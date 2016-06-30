> [Wiki](Home) ▸ [Developer Docs](Developer Docs) ▸ **Internationalization**  

### How to create eGW applications for easy translation into other languages 

The most important is to use variables for all labels, messages or any text which will appear on the user interface. When the program finds such a variable it will pass it to the lang function which retrieves the correct translation according to the users lang settings:

``` echo lang('Hello World !!!');```

### How does the translation-process works in eGW ? 

The lang function is defined in ```api/src/Egw.php``` which is executed by header.inc.php:
```php
function lang($phrase, $p1='', $p2='', ..., $p9='')
{
   return Api\Translation::translate($phrase, $p1, $p2, ..., $p9);
}
```

On every page-request, the user settings are loaded from the database into the array ```$GLOBALS['phpgw_info']['user']```. One of this preferences is the desired language. The translation class loads then the corresponding translated text into an (associative) array. On each lang-call the translation-class look if it has the label in the array and returns it, if it's there, else the original (hopefully complete and english) phrase is returned with an asterisk '*' attached at the end. 

The following definition of the lang-function shows that it can called with parameters. The syntax is: ```'%<n>'``` where ```<n>``` is a digit from 1 to 9 (in that order):

```lang('Hello %1 !!!',$user ? $user : lang('all'));```

Each application provides the translations of its labels on a per-language basis in the file egw_<language-id>.lang in its lang-directory. The exact format of theses files (eg. fields, ordering and case of the labels) is described , but I would recommend to use the TranslationTools to work with the files instead of a simple text editor. setup loads the language-files into the database, whenever I install a new app or language. Since 0.9.14.002 the eGW checks for new translation (eg. updated lang-files via cvs) on each login. 

Since 14.1 there is also a client-side API allowing to translate phrases:

```egw('appname').lang('Hello %1 !!!',$user ? $user : egw.lang('all'));```

### There is a lot more to keep into your mind, here are some common pitfalls 
<ul>
<li> <b>dont</b>: <code>lang('please confirm ').($time).lang(' if you want to delete ').$object . '.';</code>  <br />
 <b>better</b>: <code>lang('please confirm %1, if you want to delete %2.',$time,$object);</code> <br />
<ul><li>word-ordering is very different in different languages  </li>
<li>leading and trailing spaces are removed by the translation functions  </li>
</ul>
</li>
<li> <b>dont</b>: 
```php
$messages = array(
   'cant' => 'Can\'t do this!!!',
   'love' => 'Love to do it!!!'
);
echo lang($messages[$reason]);
```  
<b>better</b>:
```php
$messages = array(
   'cant' => lang('Can\'t do this!!!'),
   'love' => lang('Love to do it!!!')
);
echo $messages[$reason];
```
<ul><li>no automatic tools (like eg. the TranslationTools) will find the labels, you have to add them manualy to the english lang-file, which is error prown, as we all tend to forgot it ;-)</li></ul>
</li>
<li>
 <b>dont</b>: <code>lang('warn_about_this');</code>  <br />
 <b>better</b>: <code>lang('Warning: This can be a XYZ, be aware !!!');</code>  <br />
<ul><li> You might say as long as the label is unique and its in the lang-file it should lead to the same result. But this is only half of the story, not all foreign translations have all the phrases and in this case the user would just get <b>warn_about_this* </b> and the translator or an other developer has to guess or look in the english file what is meant with the label.</li></ul>
</li>
<li>
 <b>dont</b>: <code>lang("x not found while trying to x",$n,$pattern);</code>  <br />
 <b>better</b>: <code>lang("%1 not found while trying to '%2'",$n,$pattern);</code>  <br />
<ul><li> same story as above, if the label is missing, the message of the message gets lost. Dont just append the 2 parameters to the string without them, as this does not nicely translate to other word-orders</li></ul>
</li>
<li>
 <b>dont</b>: <code>echo $first . ' ' . lang('to') . ' ' . $last;</code>  <br />
 <b>better</b>: <code>echo lang('%1 to %2',$first,$last); </code>  <br />
<ul><li> unfortunaly there is no 1 - 1 relationship between words in different languages and specialy this small words tend to have several meanings. By includeing the 2 parameters, you put it more into a context, and make more likely to have a 1 - 1 translation. To give an example  you can use 'to' in this numerical range, but it can also be the receipient of eg. an email, which does not translate to the same word in all other languages.</li></ul>
</li>
</ul>

If you have more questions or additions to this page please add them here or mail them to <a href="https://github.com/ralfbecker" target="_blank">Ralf Becker</a>.    
> [Wiki](Home) ▸ [Developer Docs](Developer Docs) ▸ **Internationalization**  
