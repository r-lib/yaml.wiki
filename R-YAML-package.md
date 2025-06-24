The R <a href="http://yaml.org/"><acronym title="YAML ain't markup language">YAML</acronym></a> package implements the <a href="http://pyyaml.org/wiki/LibYAML">libyaml</a> YAML parser and emitter for R.
<p></p>

You can see the development history of this package <a href="http://github.com/viking/r-yaml/tree/master">here</a>.
<p></p>

<h2 id="What_is_YAML_63">  What is YAML? </h2>
<p class="p">YAML is a human-readable markup language.  With it, you can
 create easily readable documents that can be consumed by a variety of 
programming languages.</p>

<h3 id="Examples">  Examples </h3>
<p></p>

Hash of baseball teams per league:
<pre>american:
  - Boston Red Sox
  - Detroit Tigers
  - New York Yankees
national:
  - New York Mets
  - Chicago Cubs
  - Atlanta Braves
</pre>
<p></p>

Data dictionary specification:
<pre>- field: ID
  description: primary identifier
  type: integer
  primary key: yes
- field: DOB
  description: date of birth
  type: date
  format: yyyy-mm-dd
- field: State
  description: state of residence
  type: string
</pre>
<p></p>

<h2 id="Installation">  Installation </h2>
<p></p>

<h3 id="CRAN">  CRAN </h3>
<p></p>

You can install this package directly from CRAN by running (from within R):
<code>install.packages('yaml')</code>
<p></p>

<h3 id="Zip_47Tarball">  Zip/Tarball </h3>
<p></p>
 <ol>
<li> Download the appropriate zip file or tar.gz file from Github: <a href="https://github.com/viking/r-yaml/downloads">https://github.com/viking/r-yaml/downloads</a>
</li> <li> Run <code>R CMD INSTALL</code> followed by the name of the file you downloaded (as root if necessary)
</li></ol> 
<p></p>

<h3 id="Git">  Git </h3>
<p></p>
 <ol>
<li> Download the source via git: <code>git clone git://github.com/viking/r-yaml yaml</code>
</li> <li> Run <code>R CMD check yaml</code> to make sure everything is OK.
</li> <li> Run <code>R CMD INSTALL yaml</code> (as root if necessary).
</li></ol> 
<p></p>

<h2 id="Usage">  Usage </h2>
<p></p>

The <code>yaml</code> packages has two main functions: <code>yaml.load</code> and <code>as.yaml</code>.
<p></p>

<h3 id="yaml.load">  yaml.load </h3>
<p></p>

The <code>yaml.load</code> function is the YAML parsing function.  It 
accepts a YAML document as a string.  Here's a simple example that 
parses a YAML sequence:
<pre>x &lt;- "
- 1
- 2
- 3
"
yaml.load(x)  #=&gt; [1] 1 2 3
</pre>
<p></p>

<h4 id="Scalars">  Scalars </h4>
<p></p>

A YAML scalar is the basic building block of YAML documents.  Example of a YAML document with one element:
<pre>1.2345
</pre>
<p></p>

In this case, the scalar "1.2345" is typed as a <code>float</code> (or numeric) by the parser.  <code>yaml.load</code> would return a numeric vector of length 1 for this document.
<pre>yaml.load("1.2345")  #=&gt; [1] 1.2345
</pre>
<p></p>

<h4 id="Sequences">  Sequences </h4>
<p></p>

A YAML sequence is a list of elements.  Here's an example of a simple YAML sequence:
<pre>- this
- is
- a
- simple
- sequence
- of
- scalars
</pre>
<p></p>

If you pass a YAML sequence to <code>yaml.load</code>, a couple of things can happen.  If all of the elements in the sequence are uniform, <code>yaml.load</code> will return a vector of that type (i.e. character, integer, real, or logical).  If the elements are <em>not</em> uniform, <code>yaml.load</code> will return a list of the elements.  No coercion is done by default.
<p></p>

<h4 id="Maps">  Maps </h4>
<p></p>

A YAML map is a list of paired keys and values, or hash, of elements.  Here's an example of a simple YAML map:
<pre>one: 1
two: 2
three: 3
four: 4
</pre>
<p></p>

Passing a map to <code>yaml.load</code> will produce a named list by 
default.  That is, keys are coerced to strings.  Since it is possible 
for the keys of a YAML map to be almost anything (not just strings), you
 might not want <code>yaml.load</code> to return a named list.  If you want to preserve the data type of keys, you can pass <code>as.named.list = FALSE</code> to <code>yaml.load</code>.  If <code>as.named.list</code> is FALSE, <code>yaml.load</code> will create a <code>keys</code> attribute for the list it returns instead of coercing the keys into strings.
<p></p>

<h4 id="Handlers">  Handlers </h4>
<p></p>

<code>yaml.load</code> has the capability to accept custom handler functions.  With handlers, you can customize <code>yaml.load</code> to do almost anything you want.  Example of handler usage:
<p></p>

<pre>integer.handler &lt;- function(x) { as.integer(x) + 123 }
yaml.load("123", handlers = list(int = integer.handler))  #=&gt; [1] 246
</pre>
<p></p>

Handlers are passed to <code>yaml.load</code> through the <code>handlers</code> argument.  The <code>handlers</code>
 argument must be a named list of functions, where each name is the YAML
 type that you want to be handled by your function.  The functions you 
provide must accept one argument and must return an R object.
<p></p>

Handler functions will be passed a string or list, depending on the original type of the object. In the example above, <code>integer.handler</code> was passed the string "123".
<p></p>

<h5 id="Sequence_handlers">  Sequence handlers </h5>
<p class="p">Custom sequence handlers will be passed a list of objects. 
 You can then convert the list into whatever you want and return it.  
Example:</p>

<pre>sequence.handler &lt;- function(x) {
  tmp &lt;- as.numeric(x)
  tmp / 5
}
string &lt;- "
- foo
- bar
- 123
- 4.567
"
yaml.load(string, handlers = list(seq = sequence.handler))  #=&gt; [1]      NA      NA 24.6000  0.9134
</pre>
<p></p>

<h5 id="Map_handlers">  Map handlers </h5>
<p></p>

Custom map handlers work much in the same way as custom list handlers.  A
 map handler function is passed a named list, or a list with a <code>keys</code> attribute (depending on the value of <code>as.named.list</code>).  Example:
<p></p>

<pre>string &lt;- "
a: 
  - 1
  - 2
b: 
  - 3
  - 4
"
yaml.load(string, handlers = list(map = function(x) { as.data.frame(x) }))
</pre>
<p></p>

Returns:
<pre>  b a
1 3 1
2 4 2
</pre>
<p></p>

An interesting thing to note in this example is that the <code>b</code> column appears before the <code>a</code>
 column in the resulting data frame.  This is because YAML maps are 
considered to be hashes, and therefore, order is not preserved.  If you 
want an ordered map, you can use a combination of maps and sequences 
like so:
<p></p>

<pre>- a:
    - 1
    - 2
- b:
    - 3
    - 4
</pre>
<p></p>

<h3 id="yaml.load_file">  yaml.load_file </h3>
<p></p>

<code>yaml.load_file</code> does the same thing as <code>yaml.load</code>, except it reads a file from a connection. For example:
<pre>x &lt;- yaml.load_file("Data/document.yml")
</pre>
<p></p>

This function takes the same arguments as <code>yaml.load</code>, with the exception that the first argument is a filename or a connection.
<p></p>

<h3 id="as.yaml">  as.yaml </h3>
<p></p>

<code>as.yaml</code> is an S3 method used to convert R objects into YAML strings.  Example <code>as.yaml</code> usage:
<pre>x &lt;- as.yaml(1:5)
cat(x, "\n")
</pre>
<p></p>

Output from above example:
<pre>- 1
- 2
- 3
- 4
- 5
</pre>
<p></p>

<h4 id="Arguments">  Arguments </h4>
<p></p>

Here's the list of <code>as.yaml</code> arguments:

Name | Description | Default
-- | -- | --
x | the object to convert |  
line.sep | line separator to use ("\n", "\r\n", or "\r") | "\n"
indent | number of spaces to use for indenting | 2
column.major | determines if data.frames are output as column major | TRUE


<p></p>

<h5 id="column.major">  column.major </h5>
<p></p>

The <code>column.major</code> option determines how a data frame is converted into YAML.  By default, <code>column.major</code> is TRUE.
<p></p>

Example of <code>as.yaml</code> when <code>column.major</code> is TRUE:
<pre>x &lt;- data.frame(a=1:5, b=6:10)
y &lt;- as.yaml(x, column.major = TRUE)
cat(y, "\n")
</pre>
<p></p>

Outputs:
<pre>a:
  - 1
  - 2
  - 3
  - 4
  - 5
b:
  - 6
  - 7
  - 8
  - 9
  - 10
</pre>
<p></p>

Whereas:
<pre>x &lt;- data.frame(a=1:5, b=6:10)
y &lt;- as.yaml(x, column.major = FALSE)
cat(y, "\n")
</pre>
<p></p>

Outputs:
<pre>- a: 1
  b: 6
- a: 2
  b: 7
- a: 3
  b: 8
- a: 4
  b: 9
- a: 5
  b: 10
</pre>
<p></p>

<h3 id="Additional_documentation">  Additional documentation </h3>
<p></p>

For more information, run <code>help(package='yaml')</code> or <code>example('yaml-package')</code> for some examples. The R [YAML](http://yaml.org/) package implements the [libyaml](http://pyyaml.org/wiki/LibYAML) YAML parser and emitter for R.

You can see the development history of this package [here](http://github.com/viking/r-yaml/tree/master).
