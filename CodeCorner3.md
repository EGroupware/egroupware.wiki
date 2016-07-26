> [Wiki](Home) ▸ [Developer Docs](Developer Docs) ▸ [Code Corner](Code Corner) ▸ **day three**  ▸ [a day in between](CodeCorner3a) 

***
on day three we went out of base camp eGroupware and stepped into the high fields of our template system.<br />
&nbsp;
<h4>Motivation</h4>

<ul>
	<li>splitting design and layout</li>
	<li>there is no EGroupware specific dialog-editor (one part of the etemplate-app) to create the eTemplate<strong> but </strong> a EGroupware specific DTD. So any XML-Capable Editor will do.</li>
<li>Documenttypedefinition (DTD): <pre> &lt;!DOCTYPE overlay PUBLIC "-//Stylite AG//eTemplate 2//EN" "http://www.egroupware.org/etemplate2.dtd"&gt;</pre> Always add that to your .xet files</li>
	<li><strong>XSS security</strong></li>
	<li><strong>no parsing of $_POST needed</strong></li>
	<li><strong>eTemplates can be (and are usually) nested, eg. a template-field can contain an other eTemplate </strong></li>
	<li><strong>language independent interfacing:</strong> each field / cell of the template can have a label which is automaticaly run through lang() (the content of the field can be run through lang() too)</li>
	<li>they can have further keys, on loading the class picks the most appropriate one for a user</li>
        <li>templates of an app are usually stored for distribution in app/templates/default </li>
</ul>
&nbsp;

<h4>How to Setup our application the eGroupware way</h4>
Lets consider we want to rebuild our old flagship <tt>test</tt>. Remember the folderstructure?!

<hr style="text-align: left; width: 99%;" />&nbsp;
<pre>
test                                    that has to be identical to our app-name
        + setup                         files necessary for the setup Programm, give the webserver write-permission to that dir (on a development box only!)
        + inc                           class-files
        + templates                     templates, still needed to store the images and get around a lot of complains from the api
                + default
                        + images        here goes our images / icons
</pre>

<hr style="text-align: left; width: 99%;" /><br />
The optional file <tt>setup.inc.php</tt> in folder <tt>$app/setup</tt>?<br />
<tt>$app/setup/setup.inc.php</tt> should contain the information to setup your application.

<hr style="text-align: left; width: 99%;" />&nbsp;
<pre>
&lt;?php
        $setup_info['test']['name']      = 'test';
        $setup_info['test']['title']     = 'Test';
        $setup_info['test']['version']   = '0.9.001';  //anything you like, as long as it is fitting the schema of a version number
        $setup_info['test']['app_order'] = 100;        // at the end
        // $setup_info['test']['tables']    = array('egw_test'); // if there are any
        $setup_info['test']['enable']    = 1;

        /* Dependencies for this app to work */
        // if you define dependencies, you MUST meet them to get that baby on the road
	$setup_info['test']['depends'][] = array(
		'appname'  => 'api',
		'versions' => Array('16.1')
	);
</pre>

<hr style="text-align: left; width: 99%;" /><br />
Since we had our original application registered manually, we should unregister our baby, to avoid version-number conflicts that may occur, since the manually registered application had no Version Number at all.<br />
So
<ul>
	<li>unregister the manually registered test application</li>
	<li>log out of eGroupware</li>
	<li>enter the setup of eGroupware in <tt>egroupware/setup</tt></li>
	<li>enter the required login information at <strong>Setup/Config Admin Login</strong></li>
	<li>check with the <strong>Step 4 - Advanced Application Management </strong></li>
	<li>click on <strong>Manage Applications</strong></li>
	<li>look for our test application, check with install</li>
	<li>click on <strong>Save</strong></li>
	<li>if there are any errors, and there should be none (if you use eGroupware 1.3.012), ...
	<ul>
		<li>try to fix them.</li>
	</ul>
	</li>
	<li>log out</li>
	<li>Go back to user-login</li>
	<li>Apply sufficient rights for the application (This is done via the Admin dialog within eGroupware.)</li>
	<li>call the test application.</li>
</ul>
It is still there nothing changed so far exept the way we handle the setup.<br />
With the <tt>setup.inc.php</tt> we tell eGroupware how to handle our application, apply Version Numbers and all the other fancy stuff we might need later on.<br />
&nbsp;
<h4>Creating an eTemplate for the dialog</h4>
Now we need a nice edit dialog and use an editor of our choice to do that.<br />
Assume that we wanted to name our first eTemplate <em>index</em>.<br />
&nbsp;
<dl>
	<dd>
	<dl>
		<dt>Step 1</dt>
		<dd>create a file <code>index.xet</code> in the <code>templates/default</code> directory of our app <code>test</code>:<pre>test/templates/default/index.xet</pre> .</dd>
	</dl>
	</dd>
</dl>
&nbsp;

<dl>
	<dd>
	<dl>
		<dt>Step 2</dt>
		<dd> Enter the basics:
<pre>
&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;!DOCTYPE overlay PUBLIC "-//Stylite AG//eTemplate 2//EN" "http://www.egroupware.org/etemplate2.dtd"&gt;
&lt;!-- $Id$ --&gt;
&lt;overlay&gt;
&lt;/overlay&gt;
</pre>
                </dd>
	</dl>
	</dd>
</dl>
&nbsp;

<dl>
	<dd>
	<dl>
		<dt>Step 3</dt>
		<dd>put in the basic template stuff that is needed to build our template
<pre>
	&lt;template id="test.index" template="" lang="" group="0" version="1.9.101"&gt;
		&lt;grid&gt;
			&lt;columns&gt;
				&lt;column/&gt;
				&lt;column/&gt;
			&lt;/columns&gt;
			&lt;rows&gt;
				&lt;row&gt;
					&lt;description font_style="20" href="40" value="firstname" no_lang="1"/&gt;
					&lt;textbox blur="Type in a name" id="test_firstname" no_lang="1" size="25" maxlength="40"/&gt;
				&lt;/row&gt;
				&lt;row&gt;
					&lt;description value="name"/&gt;
					&lt;textbox id="test_name" size="25" maxlength="40"/&gt;
				&lt;/row&gt;
				&lt;row&gt;
					&lt;button label="new " id="new"/&gt;
					&lt;button align="right" label="submit" id="submit"/&gt;
				&lt;/row&gt;
			&lt;/rows&gt;
		&lt;/grid&gt;
	&lt;/template&gt;
</pre>
Its a template with a grid with our inputboxes and two buttons. one to clear, one to submit
</dd>
	</dl>

	</dd>
</dl>
&nbsp;

<dl>
	<dd>
	<dl>
		<dt>Step 4</dt>
		<dd>
thats a typical textbox with label up front (description), placed in a grid (for alignment)
<pre>
				&lt;row&gt;
					&lt;description font_style="20" href="40" value="firstname" no_lang="1"/&gt;
					&lt;textbox blur="Type in a name" id="test_firstname" no_lang="1" size="25" maxlength="40"/&gt;
				&lt;/row&gt;
</pre>
                </dd>
	</dl>

	<dl>
		<dd>Save your work.</dd>
	</dl>
	</dd>
</dl>
&nbsp;

<dl>
	<dd>
	<dl>
		<dt>Step 5</dt>
		<dd>now we need a button to send our data that we collect to us. </dd>
	</dl>

	<dl>
		<dd>
<pre>
				&lt;row&gt;
					&lt;button label="new " id="new"/&gt;
					&lt;button align="right" label="submit" id="submit"/&gt;
				&lt;/row&gt;
</pre>
those are buttons in a row (of a grid)
		</dd>
	</dl>
	</dd>
</dl>

<dl>
	<dd>
	<dl>
		<dt>Step 6</dt>
		<dd>Create an area to display some info before the grid</dd>
	</dl>

	<dl>
		<dd>
		<ul>
			<li>put in some separator before the grid <pre>&lt;hrule/&gt;</pre>.</li>
			<li>put in a box <pre>&lt;groupbox id="debuginfo"&gt; &lt;/groupbox&gt;</pre></li>
			<li>assign a label/caption to the box (just below the groupbox)
<pre>
&lt;groupbox id="debuginfo"&gt;
&lt;caption label="Debuginfo"/&gt;
</pre></li>
			<li>put in a grid
<pre>
			&lt;grid&gt;
				&lt;columns&gt;
					&lt;column/&gt;
				&lt;/columns&gt;
				&lt;rows&gt;
					&lt;row&gt;
						&lt;textbox multiline="true" id="message" no_lang="1" readonly="true"/&gt;
					&lt;/row&gt;
					&lt;row&gt;
						&lt;textbox lable="record-id" id="test_id" no_lang="1" readonly="true"/&gt;
					&lt;/row&gt;
				&lt;/rows&gt;
			&lt;/grid&gt;
</pre>
</li>
			<li>Save</li>
			<li>now clear cache and cookies of your browser, call <em>Clear cache and register hooks</em> in admin
			</li>
			<li>you should see your new template</li>
		</ul>
		</dd>
	</dl>
	</dd>
</dl>

<dl>
	<dd>
	<dl>
		<dt>Step 7</dt>
		<dd>Now our first eTemplate is designed.
<pre>
&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;!DOCTYPE overlay PUBLIC "-//Stylite AG//eTemplate 2//EN" "http://www.egroupware.org/etemplate2.dtd"&gt;
&lt;!-- $Id$ --&gt;
&lt;overlay&gt;
	&lt;template id="test.index" template="" lang="" group="0" version="1.9.101"&gt;
		&lt;groupbox id="debuginfo"&gt;
			&lt;caption label="Debuginfo"/&gt;
			&lt;grid&gt;
				&lt;columns&gt;
					&lt;column/&gt;
				&lt;/columns&gt;
				&lt;rows&gt;
					&lt;row&gt;
						&lt;textbox multiline="true" id="message" no_lang="1" readonly="true"/&gt;
					&lt;/row&gt;
					&lt;row&gt;
						&lt;textbox lable="record-id" id="test_id" no_lang="1" readonly="true"/&gt;
					&lt;/row&gt;
				&lt;/rows&gt;
			&lt;/grid&gt;
		&lt;/groupbox&gt;
		&lt;hrule/&gt;
		&lt;grid&gt;
			&lt;columns&gt;
				&lt;column/&gt;
				&lt;column/&gt;
			&lt;/columns&gt;
			&lt;rows&gt;
				&lt;row&gt;
					&lt;description font_style="20" href="40" value="firstname" no_lang="1"/&gt;
					&lt;textbox blur="Type in a name" id="test_firstname" no_lang="1" size="25" maxlength="40"/&gt;
				&lt;/row&gt;
				&lt;row&gt;
					&lt;description value="name"/&gt;
					&lt;textbox id="test_name" size="25" maxlength="40"/&gt;
				&lt;/row&gt;
				&lt;row&gt;
					&lt;button label="new " id="new"/&gt;
					&lt;button align="right" label="submit" id="submit"/&gt;
				&lt;/row&gt;
			&lt;/rows&gt;
		&lt;/grid&gt;
	&lt;/template&gt;
&lt;/overlay&gt;
</pre>

              </dd>
	</dl>

	<dl>
		<dd>
		<ul>
		<li>we have some input-fields to enter text</li>
		<li>we have a submit button to send our form somewhere (by default back to our very page).</li>
			<li>we have a container to hold our response</li>
		</ul>
		</dd>
	</dl>
<img src="pics/etemplate4.png" tile="our new template" alt"this is basically what you should get">
	</dd>
</dl>
<br />
ETemplate handles the complete form stuff for you. Data validation, parsing of the <tt>$_POST[...]</tt><br />
security issues, callbacks (e.g. for required field values, etc.
<dl>
	<dd>
	<dl>
		<dd><img src="pics/etemplate3.png" title="how etemplate works" alt="scheme how etemplate works"></dd>
	</dl>
	</dd>
</dl>
Doing all that, all you have to do, is handling the data.<br />
The data are transported within the $content[...] array. Each name you assign within a eTemplate will respond to named entrys in the $content[...] array. Our name will be accessible via <tt>$content['name']</tt> <br />
While you control the content of the <tt>$content[...]</tt> array, you control the behavior of your eTemplate.<br />
&nbsp;
<dl>
	<dd>
	<dl>
		<dt>Step 8</dt>
		<dd>In order to get your newly created eTemplate <strong>test.index</strong> going, you must call it from within your application. I realized that, from within a function.</dd>
	</dl>
	</dd>
</dl>
This function is added to the <em>class.test_ui.inc.php</em> file.

<hr style="text-align: left; width: 99%;" />&nbsp;
<pre>
	function index($content=null)
	{
		$debug=false;
		if (is_array($content)){
		    $debug=true;
		    // after submit
			if ($content['submit'])
			{
				$content['message']=print_r($content,true)."\n".'to continue please type a name ...';
				$content['datetime']=time();
				$content['test_firstname']='';
				$content['test_name']='';
			} elseif ($content['new'])
			{
				$content['message']='cleared form !'."\n".'to continue please type a name ...';
				$content['datetime']=time();
				$content['test_firstname']='';
				$content['test_name']='';
			}
		} else {
		    // first call
		    $content=array(
		        'message'=>'... please type a name ...',
		    );
		}
		$tpl=new etemplate('test.index');
		$tpl-&gt;set_cell_attribute('debuginfos','disabled',!$debug); 
		$tpl-&gt;exec('test.test_ui.index',$content);
		// the debug info will be displayed at the very end of the page
		//_debug_array($content);
	}
</pre>

<hr style="text-align: left; width: 99%;" />&nbsp;
<dl>
	<dd>
	<dl>
		<dt>Step 9</dt>
		<dd>Since you want to be able to call that function from the eGroupware as function call or link or redirekt-link, you have to add the function name to the public_functions array.</dd>
	</dl>
	</dd>
</dl>

<hr style="text-align: left; width: 99%;" />&nbsp;
<pre>
var $public_functions = array(
    'testinterface' =&gt; True,
    'index'    =&gt; True,
    );
</pre>

<hr style="text-align: left; width: 99%;" />&nbsp;
<dl>
	<dd>
	<dl>
		<dt>Step 10</dt>
		<dd>You should add a constructor to your test_ui class:</dd>
	</dl>
	</dd>
</dl>

<hr style="text-align: left; width: 99%;" />&nbsp;
<pre>
 // construktor
 function test_ui()
    {
      $GLOBALS['egw_info']['flags']['app_header']='test-Application';
      
      $this-&gt;tmpl =&amp; CreateObject('etemplate.etemplate', 'test.index');
      $this-&gt;bo   =&amp; CreateObject('test.botest');
      $this-&gt;html =&amp; $GLOBALS['egw']-&gt;html;
                
      if(!@is_object($GLOBALS['egw']-&gt;js))
      {
           $GLOBALS['egw']-&gt;js =&amp; CreateObject('phpgwapi.javascript');
      }

    }
</pre>

<hr style="text-align: left; width: 99%;" />&nbsp;
<dl>
	<dd>
	<dl>
		<dt>Step 11</dt>
		<dd>If we add <tt>echo "&lt;a href='".$GLOBALS['egw']-&gt;link('/index.php',array('menuaction' =&gt; 'test.test_ui.index'))."'&gt; Call the eTemplate version &lt;/a&gt; &lt;br&gt;";</tt> to our <em>old</em> function <em>testinterface</em> just before the creation of the footer, we have a link to start up our new eTemplate.</dd>
	</dl>

	<dl>
		<dd>Sure thing, you can call your eTemplate - which is wrapped in a function from your test/index.php:</dd>
		<dd><tt>header('Location: ../index.php?menuaction=test.test_ui.index');</tt></dd>
	</dl>
	</dd>
</dl>
&nbsp;

<dl>
	<dd>
	<dl>
		<dt>Step 12</dt>
		<dd>If you wanted to have some fancy title for your Application, different from your application name. Set the <strong>app_header</strong> (as I did) within the constructor:</dd>
	</dl>

	<dl>
		<dd><tt>$GLOBALS['egw_info']['flags']['app_header']='My fancy application title';</tt></dd>
	</dl>
	</dd>
</dl>
<br />
Now we have our application converted to the eTemplate way of eGroupware. As you can see in the code of the function, I added a few fields to the eTemplate. You can see that I handle data of the <tt>$content[...]</tt> array and assign them to fields that I have not talked about.<br />
<br />
The index function is called from our index.php file, from a link out of our old application or as callback for this form / dialog. In that case $content is an array with the content the user put into the fields of the dialog.<br />
&nbsp;
<h4>Let first have a look what happend if we called the first time (or what we do to show the dialog again with the changed data)</h4>
&nbsp;

<ul>
	<li>the $content array is set up with our internal data-array (which is empty on the first call) and the message</li>
	<li>$readonlys: if a fieldname is set in $readonlys to True, its content is displayed readonly (for regular fields like type Text) or left out for buttons (we use this later)</li>
	<li>at last we call etemplate::exec to show the template with the content from $content and set the function itself as callback for the dialog / form.</li>
</ul>
&nbsp;

<h4>Now let's have a look what happens if the user submits the form and our callback is called.</h4>
&nbsp;

<ul>
	<li>the callback (this function) is not the submit-address of the form, the form get's always submitted to the function process_exec of the etemplate class. This function changes for some field-types the content (eg. a date-field consists of 3 single fields, process_exec takes care that it is delivered back as timestamp, as we set it in content before). It can even submit the form back to the user. In this case the callback is NOT called. The same is true if an int field contains letters or is not within the minimum or maximum set. <em>For the specialist process_exec uses $_POST and ignores $_GET set as query in the url. </em></li>
	<li>if <tt>$content['submit']</tt> is set, the [Submit] button has been pressed ('submit' is the name NOT the label of the Submit button).</li>
	<li>after that the content array is filled again as described above.</li>
</ul>
&nbsp;

<h4>What do we have</h4>
Using the eTemplate we have now splitted the display of the userinterface from its processing code.<br />
The structured developing techniques of the CodingRules - the 3-tier-approach (<em>UI &gt; BO &gt; SO !!!</em>) - enables us to split the layers of our application, and handle certain stuff at the right level (e.g. time -&gt; user/system) and just there.<br />
