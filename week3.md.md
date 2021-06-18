```css
/* CSS Syntax */
p {
  color: red;
}
```

A CSS selector selects the elements of HTML to style.

---

<h2><a href="https://www.w3schools.com/css/css_selectors.asp">All CSS Simple Selectors</a></h2>
<div class="w3-responsive">
<table class="w3-table-all notranslate">
  <tr>
    <th style="width:20%">Selector</th>
    <th style="width:20%">Example</th>
    <th>Example description</th>
  </tr>
  <tr>
    <td><a href="https://www.w3schools.com/cssref/sel_id.asp">#<i>id</i></a></td>
    <td class="notranslate">#firstname</td>
    <td>Selects the element with id=&quot;firstname&quot;</td>
  </tr>
  <tr>
    <td><a href="https://www.w3schools.com/cssref/sel_class.asp">.<i>class</i></a></td>
    <td class="notranslate">.intro</td>
    <td>Selects all elements with class=&quot;intro&quot;</td>
  </tr>
  <tr>
    <td><em><a href="https://www.w3schools.com/cssref/sel_element_class.asp">element.class</a></em></td>
    <td class="notranslate">p.intro</td>
    <td>Selects only &lt;p&gt; elements with class=&quot;intro&quot;</td>
  </tr>
  <tr>
    <td><a href="https://www.w3schools.com/cssref/sel_all.asp">*</a></td>
    <td class="notranslate">*</td>
    <td>Selects all elements</td>
  </tr>
  <tr>
    <td><i><a href="https://www.w3schools.com/cssref/sel_element.asp">element</a></i></td>
    <td class="notranslate">p</td>
    <td>Selects all &lt;p&gt; elements</td>
  </tr>
  <tr>
    <td><i><a href="https://www.w3schools.com/cssref/sel_element_comma.asp">element,element,..</a></i></td>
    <td class="notranslate">div, p</td>
    <td>Selects all &lt;div&gt; elements and all &lt;p&gt; elements</td>
  </tr>
</table>
</div>

---

<h2><a href="https://www.w3schools.com/css/css_combinators.asp">All CSS Combinator Selectors</a></h2>
<div class="w3-responsive">
<table class="w3-table-all notranslate">
  <tr>
    <th style="width:20%">Selector</th>
    <th style="width:20%">Example</th>
    <th>Example description</th>
  </tr>
  <tr>
    <td><a href="https://www.w3schools.com/cssref/sel_element_element.asp"><i>element</i> <i>element</i></a></td>
    <td class="notranslate">div p</td>
    <td>Selects all &lt;p&gt; elements inside &lt;div&gt; elements</td>
  </tr>
  <tr>
    <td><a href="https://www.w3schools.com/cssref/sel_element_gt.asp"><i>element</i>&gt;<i>element</i></a></td>
    <td class="notranslate">div &gt; p</td>
    <td>Selects all &lt;p&gt; elements where the parent is a &lt;div&gt; element</td>
  </tr>
  <tr>
    <td><a href="https://www.w3schools.com/cssref/sel_element_pluss.asp"><i>element</i>+<i>element</i></a></td>
    <td class="notranslate">div + p</td>
    <td>Selects the first &lt;p&gt; element that are placed immediately after &lt;div&gt; elements</td>
  </tr>
  <tr>
    <td><a href="https://www.w3schools.com/cssref/sel_gen_sibling.asp"><i>element1</i>~<i>element2</i></a></td>
    <td>p ~ ul</td>
    <td>Selects every &lt;ul&gt; element that are preceded by a &lt;p&gt; element</td>
  </tr>
</table>
</div>