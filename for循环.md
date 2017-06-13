# for-in
for IN  FOR


<div class="entry-content" itemprop="articleBody" data-no-instant="">
<p><strong><span class="wp_keywordlink"><a href="http://caibaojian.com/t/javascript" title="javascript常用代码大全">javascript</a></span> for...in 语句</strong></p>
<p>for...in 语句用于对数组或者对象的属性进行循环操作。</p>
<p>for ... in 循环中的<span class="wp_keywordlink"><a href="http://caibaojian.com/c/code" title="代码">代码</a></span>每执行一次，就会对数组的元素或者对象的属性进行一次操作。</p>
<p>Tip:for-in循环应该用在非数组对象的遍历上，使用for-in进行循环也被称为“枚举”。</p>
<p><strong>语法：</strong></p>
<pre style="margin: 15px 0; font: 100 12px/18px monaco, andale mono, courier new; padding: 10px 12px; border: #ccc 1px solid; border-left-width: 4px; background-color: #fefefe; box-shadow: 0 0 4px #eee; word-break: break-all; word-wrap: break-word; color: #444;"><span style="color: #708;">for</span> (<span style="color: #000;">变</span><span style="color: #000;">量</span> <span style="color: #708;">in</span> <span style="color: #000;">对</span><span style="color: #000;">象</span>)
{
    <span style="color: #000;">在</span><span style="color: #000;">此</span><span style="color: #000;">执</span><span style="color: #000;">行</span><span style="color: #000;">代</span><span style="color: #000;">码</span>
}</pre>
<p>“变量”用来指定变量，指定的变量可以是数组元素，也可以是对象的属性。</p>
<p><strong>实例：使用 for ... in 循环遍历数组。</strong></p>
<pre style="margin: 15px 0; font: 100 12px/18px monaco, andale mono, courier new; padding: 10px 12px; border: #ccc 1px solid; border-left-width: 4px; background-color: #fefefe; box-shadow: 0 0 4px #eee; word-break: break-all; word-wrap: break-word; color: #444;"><span style="color: #170;">&lt;html</span><span style="color: #170;">&gt;</span>
<span style="color: #170;">&lt;body</span><span style="color: #170;">&gt;</span>
<span style="color: #170;">&lt;script</span> <span style="color: #00c;">type</span>=<span style="color: #a11;">"text/javascript"</span><span style="color: #170;">&gt;</span>
var x
var mycars = new Array()
mycars[0] = "Saab"
mycars[1] = "Volvo"
mycars[2] = "BMW"
for (x in mycars)
{
document.write(mycars[x] + "<span style="color: #170;">&lt;br</span> <span style="color: #170;">/&gt;</span>")
}
<span style="color: #170;">&lt;/script</span><span style="color: #170;">&gt;</span>
<span style="color: #170;">&lt;/body</span><span style="color: #170;">&gt;</span>
<span style="color: #170;">&lt;/html</span><span style="color: #170;">&gt;</span></pre>
<p>应用可见这里：<a href="http://caibaojian.com/js-max-repeat.html">http://caibaojian.com/js-max-repeat.html</a></p>
<p>注意一：for in循环不会按照属性的下标来排列输出。<a href="http://www.cnblogs.com/rubylouvre/p/3396042.html">http://www.cnblogs.com/rubylouvre/p/3396042.html</a></p>
<pre style="margin: 15px 0; font: 100 12px/18px monaco, andale mono, courier new; padding: 10px 12px; border: #ccc 1px solid; border-left-width: 4px; background-color: #fefefe; box-shadow: 0 0 4px #eee; word-break: break-all; word-wrap: break-word; color: #444;"><span style="color: #a11;">"first"</span>:<span style="color: #a11;">"first"</span>,
   <span style="color: #a11;">"zoo"</span>:<span style="color: #a11;">"zoo"</span>,
  <span style="color: #a11;">"2"</span>:<span style="color: #a11;">"2"</span>,
  <span style="color: #a11;">"34"</span>:<span style="color: #a11;">"34"</span>,
  <span style="color: #a11;">"1"</span>:<span style="color: #a11;">"1"</span>,
  <span style="color: #a11;">"second"</span>:<span style="color: #a11;">"second"</span>
};
<span style="color: #708;">for</span> (<span style="color: #708;">var</span> <span style="color: #000;">i</span> <span style="color: #708;">in</span> <span style="color: #000;">obj</span>) { <span style="color: #000;">console</span>.<span style="color: #000;">log</span>(<span style="color: #000;">i</span>); };
<span style="color: #000;">输</span><span style="color: #000;">出</span><span style="color: #000;">：</span>
<span style="color: #164;">1</span>
<span style="color: #164;">2</span>
<span style="color: #164;">34</span>
<span style="color: #000;">first</span>
<span style="color: #000;">zoo</span>
<span style="color: #000;">second</span></pre>
<p>执行时按chrome执行，先把当中的非负整数键提出来，排序好输出，然后将剩下的定义时的顺序输出。由于这个奇葩的设定，让avalon的ms-with对象排序不按预期输出了。只能强制用户不要以纯数字定义键名。</p>
<p>实例1:在数组的原型对象上定义了一个新的属性，使用for循环没出现问题</p>
<pre style="margin: 15px 0; font: 100 12px/18px monaco, andale mono, courier new; padding: 10px 12px; border: #ccc 1px solid; border-left-width: 4px; background-color: #fefefe; box-shadow: 0 0 4px #eee; word-break: break-all; word-wrap: break-word; color: #444;"><span style="color: #708;">function</span> <span style="color: #000;">getNewArray</span>(){
<span style="color: #708;">var</span> <span style="color: #00f;">array</span>=[<span style="color: #164;">1</span>,<span style="color: #164;">2</span>,<span style="color: #164;">3</span>,<span style="color: #164;">4</span>,<span style="color: #164;">5</span>];
<span style="color: #000;">Array</span>.<span style="color: #000;">prototype</span>.<span style="color: #000;">age</span>=<span style="color: #164;">13</span>;
<span style="color: #708;">var</span> <span style="color: #00f;">result</span> = [];
<span style="color: #708;">for</span>(<span style="color: #708;">var</span> <span style="color: #00f;">i</span>=<span style="color: #164;">0</span>;<span style="color: #000-2;">i</span>&lt;<span style="color: #000-2;">array</span>.<span style="color: #000;">length</span>;<span style="color: #000-2;">i</span>++){
<span style="color: #000-2;">result</span>.<span style="color: #000;">push</span>(<span style="color: #000-2;">array</span>[<span style="color: #000-2;">i</span>]);
}
<span style="color: #000;">alert</span>(<span style="color: #000-2;">result</span>.<span style="color: #000;">join</span>(<span style="color: #a11;">''</span>));
}</pre>
<p>实例2：采用了for&nbsp;in循环,但是给我们期望的一样还是得到了12345的正确结果</p>
<pre style="margin: 15px 0; font: 100 12px/18px monaco, andale mono, courier new; padding: 10px 12px; border: #ccc 1px solid; border-left-width: 4px; background-color: #fefefe; box-shadow: 0 0 4px #eee; word-break: break-all; word-wrap: break-word; color: #444;"><span style="color: #708;">function</span> <span style="color: #000;">getArrayTwo</span>(){
<span style="color: #708;">var</span> <span style="color: #00f;">array</span>=[<span style="color: #164;">1</span>,<span style="color: #164;">2</span>,<span style="color: #164;">3</span>,<span style="color: #164;">4</span>,<span style="color: #164;">5</span> ];
<span style="color: #708;">var</span> <span style="color: #00f;">result</span>=[];
<span style="color: #708;">for</span>(<span style="color: #708;">var</span> <span style="color: #00f;">i</span> <span style="color: #708;">in</span> <span style="color: #000-2;">array</span>){
<span style="color: #000-2;">result</span>.<span style="color: #000;">push</span>(<span style="color: #000-2;">array</span>[<span style="color: #000-2;">i</span>]);
}
<span style="color: #000;">alert</span>(<span style="color: #000-2;">result</span>.<span style="color: #000;">join</span>(<span style="color: #a11;">''</span>));
}</pre>
<p>实例3：给原型添加属性之后，默认情况下枚举，最后输出1234513</p>
<pre style="margin: 15px 0; font: 100 12px/18px monaco, andale mono, courier new; padding: 10px 12px; border: #ccc 1px solid; border-left-width: 4px; background-color: #fefefe; box-shadow: 0 0 4px #eee; word-break: break-all; word-wrap: break-word; color: #444;"><span style="color: #708;">function</span> <span style="color: #000;">getNewArrayTwo</span>(){
<span style="color: #708;">var</span> <span style="color: #00f;">array</span>=[<span style="color: #164;">1</span>,<span style="color: #164;">2</span>,<span style="color: #164;">3</span>,<span style="color: #164;">4</span>,<span style="color: #164;">5</span> ];
<span style="color: #000;">Array</span>.<span style="color: #000;">prototype</span>.<span style="color: #000;">age</span>=<span style="color: #164;">13</span>;
<span style="color: #708;">var</span> <span style="color: #00f;">result</span>=[];
<span style="color: #708;">for</span>(<span style="color: #708;">var</span> <span style="color: #00f;">i</span> <span style="color: #708;">in</span> <span style="color: #000-2;">array</span>){
<span style="color: #000-2;">result</span>.<span style="color: #000;">push</span>(<span style="color: #000-2;">array</span>[<span style="color: #000-2;">i</span>]);
}
<span style="color: #000;">alert</span>(<span style="color: #000-2;">result</span>.<span style="color: #000;">join</span>(<span style="color: #a11;">''</span>));
}</pre>
<p>所以建议不要对数组执行for&nbsp;in循环，事实上，在高性能javascript这本书中,也强调了for&nbsp;in循环的不好,因为它总是会访问该对象的原型,看下原型上是否有属性,这在无意中就给遍历增加了额外的压力。</p>
<p><strong> 解决方法：</strong></p>
<p>如果某个对象具有给定名称的属性,那么Object.prototype.hasOwnProperty(name)返回true。如果该对象是从原型链中继承了该属性,或者根本没有这样的一个属性,则返回false。通过hasOwnProperty限定for&nbsp;in循环在当前中遍历,而不用去考虑它的原型属性。</p>
<pre style="margin: 15px 0; font: 100 12px/18px monaco, andale mono, courier new; padding: 10px 12px; border: #ccc 1px solid; border-left-width: 4px; background-color: #fefefe; box-shadow: 0 0 4px #eee; word-break: break-all; word-wrap: break-word; color: #444;"><span style="color: #708;">function</span> <span style="color: #000;">finalArray</span>(){
<span style="color: #708;">var</span> <span style="color: #00f;">array</span>=[<span style="color: #164;">1</span>,<span style="color: #164;">2</span>,<span style="color: #164;">3</span>,<span style="color: #164;">4</span>,<span style="color: #164;">5</span> ];
<span style="color: #000;">Array</span>.<span style="color: #000;">prototype</span>.<span style="color: #000;">age</span>=<span style="color: #164;">13</span>;
<span style="color: #708;">var</span> <span style="color: #00f;">result</span>=[];
<span style="color: #708;">for</span>(<span style="color: #708;">var</span> <span style="color: #00f;">i</span> <span style="color: #708;">in</span> <span style="color: #000-2;">array</span>){
<span style="color: #708;">if</span>(<span style="color: #000-2;">array</span>.<span style="color: #000;">hasOwnProperty</span>(<span style="color: #000-2;">i</span>)){
<span style="color: #000-2;">result</span>.<span style="color: #000;">push</span>(<span style="color: #000-2;">array</span>[<span style="color: #000-2;">i</span>]);
}
}
<span style="color: #000;">alert</span>(<span style="color: #000-2;">result</span>.<span style="color: #000;">join</span>(<span style="color: #a11;">''</span>));
}</pre>
<p><strong>注意事项：</strong></p>
<p>1.有一部分浏览器,例如早期的safari浏览器,不支持这个方法</p>
<p>2.对象经常被用作哈希值,这就是存在hasOwnProperty被另外的属性屏蔽的风险（但是我估计没有人那么无聊使用这个属性）</p>
											</div>
