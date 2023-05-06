Linux-Auto-Customizer is a powerful tool that can save you time and effort by automating the installation process and resolving dependencies automatically. In this article, we'll provide you with step-by-step instructions on how to use this tool to install software packages and customize your Linux environment.
***


### Step 1: Download and Install Linux-Auto-Customizer

Before you can use Linux-Auto-Customizer, you'll need to download and install it on your Linux machine. [Here's how to do it.](https://github.com/AleixMT/Linux-Auto-Customizer/wiki/Getting-started)

### Step 2: Installing Software Packages

Once you have installed Linux-Auto-Customizer, you can use it to install features with ease.

- Open a new terminal on your Linux machine.
- Run the following command to install a feature using the Linux-Auto-Customizer:

Example _(install git using customizer with -o argument)_:

```sudo customizer-install -o git```

## List of arguments
Arguments provides a way to customize the behavior of the Customizer by allowing external values to be used within the function's code.


### Add arguments to the install.sh to make its uses for the program

Example _(install code using customizer with -o and -v arguments)_:

<code>customizer-install -v -o code</code>
<br/>
<h2>Arguments definition and examples</h2>
<ul>
<li>> <code>--commands</code> prints a list of the arguments</li>
 <ul>
 <li><code>customizer-install --commands</code></li>
 </ul>
<br/>
<li>> <code>-v</code> Mode verbose</li>
 <ul>
 <li><code>customizer-install -v name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-q</code> Quiet the visual output</li>
 <ul>
 <li><code>customizer-install -q name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-s</code> Skip if installed</li>
 <ul>
 <li><code>customizer-install -s name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-o</code> Overwrite</li>
 <ul>
 <li><code>customizer-install -o name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-e</code> Exit on error enabled</li>
 <ul>
 <li><code>customizer-install -e name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-i</code> Ignore errors enabled</li>
 <ul>
 <li><code>customizer-install -i name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-d</code> AutoClean is not performed</li>
 <ul>
 <li><code>customizer-install -d name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-c</code> AutoClean is performed</li>
 <ul>
 <li><code>customizer-install -c name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-C</code> AutoClean and AutoRemove is performed</li>
 <ul>
 <li><code>customizer-install -C name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-k</code> Don't update system</li>
 <ul>
 <li><code>sudo customizer-install -k name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-u</code> Update the system</li>
 <ul>
 <li><code>sudo customizer-install -u name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-U</code> Update and Upgrade</li>
 <ul>
 <li><code>sudo customizer-install -U name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-f</code> Add program to favorite bar (Ubuntu)</li>
 <ul>
 <li><code>customizer-install install.sh -f name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-z</code> Program does not appear in favorite bar</li>
 <ul>
 <li><code>customizer-install -z name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-a</code> This program autostarts when system session is started</li>
 <ul>
 <li><code>customizer-install -a name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-r</code> This program does not autostart</li>
 <ul>
 <li><code>customizer-install -r name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-n</code> Not install</li>
 <ul>
 <li><code>customizer-install name_of_feature_1 -n name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-y</code> Negate not install</li>
 <ul>
 <li><code>customizer-install name_of_feature_1 -n name_of_feature -y name_of_feature_3</code></li>
<br/>
 </ul>
<li>> <code>-p</code> Check privileges</li>
 <ul>
 <li><code>customizer-install -p name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-P</code> Skip privileges check</li>
 <ul>
 <li><code>sudo customizer-install -P name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-t</code> Do not cache</li>
 <ul>
 <li><code>customizer-install -t name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-T</code> Cache installation</li>
 <ul>
 <li><code>customizer-install -T name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-O</code> Use package manager overwrite</li>
 <ul>
 <li><code>customizer-install -O name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-x</code> Do not allow package manager overwrite</li>
 <ul>
 <li><code>customizer-install -x name_of_feature</code></li>
 </ul>
<br/>
<li>> <code>-h</code> help</li>
 <ul>
 <li><code>customizer-install -h</code></li>
 </ul>
<br/>
<li>> <code>-H</code> Create help file with table</li>
 <ul>
 <li><code>customizer-install -H</code></li>
 </ul>
<br/>
<li>> <code>--debug</code> Debug customizer functioning from terminal. Type <code>exit</code> to end debug mode</li>
 <ul>
 <li><code>customizer-install --debug</code></li>
 </ul>
<br/>
<li>> <code>--readme</code> Create readme file</li>
 <ul>
 <li><code>customizer-install --readme</code></li>
 </ul>
<br/>
</ul>
<p> More information about each argument is explained in each page. </p>
<p> For more information about an individual argument functioning, consult the argument's wiki page. </p>

We hope the usage of Customizer is properly explained, for more details go to [Home page](https://github.com/AleixMT/Linux-Auto-Customizer/wiki).

## Summary

<p>Use the argument positioning command install / uninstall with the proper arguments to personalize the installation</p>

* Remember that they are cyclic and keep applying for the next feature in the list.
* To avoid previous behaviour, use special arguments to negate the functioning of the argument if any more programs are going to be managed.

