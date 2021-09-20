
<h1>Welcome to the Linux-Auto-Customizer wiki!</h1>
<p> Clone the repository </p>
<code>git clone http://github.com/AleixMT/Linux-Auto-Customizer</code>
</a><p>You can either download a `.zip` file containing the repository from github clicking <a href="https://github.com/AleixMT/Linux-Auto-Customizer/archive/master.zip">here</a>.</p>

<p> Navigate to folder and to run installations use:</p>
<code>bash install.sh any_program</code> 

<code> sudo bash uninstall.sh program_to_uninstall </code>

<p> is used to delete it from your system. ☕</p>

<h2> List of arguments </h2>
<p>Small description</p>


<h3>Add arguments to the install.sh to make its uses for the program</h3>
<code>bash install.sh -v -o code</code>
<br/>
<h2>Arguments definition and examples</h2>
<ul>
<li>> <code>--commands</code> prints a list of the arguments</li>
 <ul>
 <li><code>bash install.sh --commands</code></li>
 </ul>
<br/>
<li>> <code>-v</code> Mode verbose</li>
 <ul>
 <li><code>bash install.sh -v name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-q</code> Quiet the visual output</li>
 <ul>
 <li><code>bash install.sh -q name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-s</code> Skip if installed</li>
 <ul>
 <li><code>bash install.sh -s name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-o</code> Overwrite</li>
 <ul>
 <li><code>bash install.sh -o name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-e</code> Exit on error enabled</li>
 <ul>
 <li><code>bash install.sh -e name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-i</code> Ignore errors enabled</li>
 <ul>
 <li><code>bash install.sh -i name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-d</code> AutoClean is not performed</li>
 <ul>
 <li><code>bash install.sh -d name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-c</code> AutoClean is performed</li>
 <ul>
 <li><code>bash install.sh -c name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-C</code> AutoClean and AutoRemove is performed</li>
 <ul>
 <li><code>bash install.sh -C name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-k</code> Don't update system</li>
 <ul>
 <li><code>sudo bash install.sh -k name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-u</code> Update the system</li>
 <ul>
 <li><code>sudo bash install.sh -u name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-U</code> Update and Upgrade</li>
 <ul>
 <li><code>sudo bash install.sh -U name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-f</code> Add program to favorite bar (Ubuntu)</li>
 <ul>
 <li><code>bash install.sh -f name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-z</code> Program does not appear in favorite bar</li>
 <ul>
 <li><code>bash install.sh -z name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-a</code> This program autostarts when system session is started</li>
 <ul>
 <li><code>bash install.sh -a name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-r</code> This program does not autostart</li>
 <ul>
 <li><code>bash install.sh -r name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-n</code> Not install</li>
 <ul>
 <li><code>bash install.sh name_of_feature_1 -n name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-y</code> Negate not install</li>
 <ul>
 <li><code>bash install.sh name_of_feature_1 -n name_of_feature -y name_of_feature_3</code></li>
<br/>
 </ul>
<li>> <code>-p</code> Check privileges</li>
 <ul>
 <li><code>bash install.sh -p name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-P</code> Skip privileges check</li>
 <ul>
 <li><code>sudo bash install.sh -P name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-t</code> Do not cache</li>
 <ul>
 <li><code>bash install.sh -t name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-T</code> Cache installation</li>
 <ul>
 <li><code>bash install.sh -T name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-O</code> Use package manager overwrite</li>
 <ul>
 <li><code>bash install.sh -O name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-x</code> Do not allow package manager overwrite</li>
 <ul>
 <li><code>bash install.sh -x name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-h</code> help</li>
 <ul>
 <li><code>bash install.sh -h</code></li>
 </ul>
<br/>
<li>> <code>-H</code> Create help file with table</li>
 <ul>
 <li><code>bash install.sh -H</code></li>
 </ul>
<br/>
<li>> <code>--debug</code> Debug customizer functioning from terminal. Type <code>exit</code> to end debug mode</li>
 <ul>
 <li><code>bash install.sh --debug</code></li>
 </ul>
<br/>
<li>> <code>--readme</code> Create readme file</li>
 <ul>
 <li><code>bash install.sh --readme</code></li>
 </ul>
<br/>
</ul>
<p> More information about each argument is explained in each page. </p>
<p> For more information about an individual argument functioning, consult the argument's wiki page. </p>

<p> We hope the usage of Customizer is properly explained, for more details go to Home page. </p>

<h2> Summary </h2>
<p>Use the argument positioning command install / uninstall with the proper arguments to personalize the installation</p>

* Remember that they are cyclic and keep applying for the next feature in the list.
* To avoid previous behaviour, use special arguments to negate the functioning of the argument if any more programs are going to be managed.

