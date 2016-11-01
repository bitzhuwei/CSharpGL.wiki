<span style="font-family: 'Microsoft YaHei'; font-size: 18px;">CSharpGL(37)创建和使用VBO的最佳方式</span>

# <span style="font-family: 'Microsoft YaHei';"><span style="font-size: 18px;">开始</span></span>

近日在OpenGL红宝书上看到这样的讲解。

&nbsp;![](http://images2015.cnblogs.com/blog/383191/201611/383191-20161101135138361-2014353528.png)

其核心意思是，在创建VBO时用

<div class="cnblogs_code">
<pre>glBufferData(GL_ARRAY_BUFFER, length, NULL, GL_STATIC_DRAW);</pre>
</div>

来初始化buffer占用的内存（此内存在GPU端），其中的&nbsp;<span class="cnblogs_code">NULL</span>&nbsp;表示并未初始化数据（即此buffer中的数据是随机值，类似在C语言中刚刚创建一个数组&nbsp;<span class="cnblogs_code"><span style="color: #0000ff;">int</span> x[<span style="color: #800080;">10</span>];</span>&nbsp;的情况）。

这样，就不必在CPU端申请大量内存了。接下来需要初始化buffer数据时，用

<div class="cnblogs_code">
<pre><span style="color: #008080;">1</span>     IntPtr pointer =<span style="color: #000000;"> buffer.MapBuffer(MapBufferAccess.WriteOnly);
</span><span style="color: #008080;">2</span>     <span style="color: #0000ff;">var</span> array = (vec3*<span style="color: #000000;">)pointer.ToPointer();
</span><span style="color: #008080;">3</span>     <span style="color: #0000ff;">for</span> (<span style="color: #0000ff;">int</span> i = <span style="color: #800080;">0</span>; i &lt; length; i++<span style="color: #000000;">)
</span><span style="color: #008080;">4</span> <span style="color: #000000;">    {
</span><span style="color: #008080;">5</span>         array[i] = <span style="color: #0000ff;">this</span><span style="color: #000000;">.model.positions[i];
</span><span style="color: #008080;">6</span> <span style="color: #000000;">    }
</span><span style="color: #008080;">7</span>     ptr.UnmapBuffer();</pre>
</div>

来直接操作GPU上的数据即可。

使用这种方式，省去了<span style="color: #ff0000;">_在__CPU__端创建大规模非托管数组并上传到GPU__端_</span>的步骤，直接在GPU端创建了buffer，且所需代码更少，可以说是目前我找到的最佳方式。

因此我在CSharpGL中集成并使用了这种方式。

# 顶点属性buffer

CSharpGL中，用于描述顶点属性数组（Vertex Buffer Object）的类型是&nbsp;<span class="cnblogs_code">VertexAttributeBufferPtr</span>&nbsp;。以前，我们可以通过如下的方式创建&nbsp;<span class="cnblogs_code">VertexAttributeBufferPtr</span>&nbsp;。

<div class="cnblogs_code">
<pre><span style="color: #008080;"> 1</span>     <span style="color: #008000;">//</span><span style="color: #008000;"> 先在CPU端创建非托管数组VertexAttributeBuffer&lt;vec3&gt;对象</span>
<span style="color: #008080;"> 2</span> <span style="color: #0000ff;">using</span> (<span style="color: #0000ff;">var</span> buffer = <span style="color: #0000ff;">new</span> VertexAttributeBuffer&lt;vec3&gt;<span style="color: #000000;">(
</span><span style="color: #008080;"> 3</span> <span style="color: #000000;">        varNameInShader, VertexAttributeConfig.Vec3, BufferUsage.StaticDraw))
</span><span style="color: #008080;"> 4</span> <span style="color: #000000;">    {
</span><span style="color: #008080;"> 5</span>         buffer.Alloc(<span style="color: #0000ff;">this</span>.model.positions.Length);<span style="color: #008000;">//</span><span style="color: #008000;"> 在CPU端申请内存</span>
<span style="color: #008080;"> 6</span>         <span style="color: #0000ff;">unsafe</span><span style="color: #008000;">//</span><span style="color: #008000;"> 使用指针快速初始化</span>
<span style="color: #008080;"> 7</span> <span style="color: #000000;">        {
</span><span style="color: #008080;"> 8</span>             <span style="color: #0000ff;">var</span> array = (vec3*<span style="color: #000000;">)buffer.Header.ToPointer();
</span><span style="color: #008080;"> 9</span>             <span style="color: #0000ff;">for</span> (<span style="color: #0000ff;">int</span> i = <span style="color: #800080;">0</span>; i &lt; <span style="color: #0000ff;">this</span>.model.positions.Length; i++<span style="color: #000000;">)
</span><span style="color: #008080;">10</span> <span style="color: #000000;">            {
</span><span style="color: #008080;">11</span>                 array[i] = <span style="color: #0000ff;">this</span><span style="color: #000000;">.model.positions[i];
</span><span style="color: #008080;">12</span> <span style="color: #000000;">            }
</span><span style="color: #008080;">13</span> <span style="color: #000000;">        }
</span><span style="color: #008080;">14</span>         <span style="color: #008000;">//</span><span style="color: #008000;"> 将CPU端的VertexAttributeBuffer&lt;vec3&gt;上传到GPU，获得我们需要的buffer对象。</span>
<span style="color: #008080;">15</span>         positionBufferPtr =<span style="color: #000000;"> buffer.GetBufferPtr();
</span><span style="color: #008080;">16</span>     }<span style="color: #008000;">//</span><span style="color: #008000;"> using结束，释放VertexAttributeBuffer&lt;vec3&gt;申请的非托管内存。</span>
<span style="color: #008080;">17</span>     <span style="color: #0000ff;">return</span> positionBufferPtr;</pre>
</div>

可见，这种方式实际上是按下面的步骤创建VBO的。注意其中的data不是&nbsp;<span class="cnblogs_code">NULL</span>&nbsp;。

<div class="cnblogs_code">
<pre><span style="color: #008080;">1</span>     <span style="color: #0000ff;">uint</span>[] buffers = <span style="color: #0000ff;">new</span> <span style="color: #0000ff;">uint</span>[<span style="color: #800080;">1</span><span style="color: #000000;">];
</span><span style="color: #008080;">2</span>     glGenBuffers(<span style="color: #800080;">1</span><span style="color: #000000;">, buffers);
</span><span style="color: #008080;">3</span>     <span style="color: #0000ff;">const</span> <span style="color: #0000ff;">uint</span> target =<span style="color: #000000;"> OpenGL.GL_ARRAY_BUFFER;
</span><span style="color: #008080;">4</span>     glBindBuffer(target, buffers[<span style="color: #800080;">0</span><span style="color: #000000;">]);
</span><span style="color: #008080;">5</span> <span style="color: #000000;">    glBufferData(target, length, data, usage);
</span><span style="color: #008080;">6</span>     glBindBuffer(target, <span style="color: #800080;">0</span>);</pre>
</div>

这种方式需要先在CPU端申请一块内存，初始化数据，之后才能上传到GPU端。现在我们用新的方式创建buffer，就不需要在CPU端申请内存了。

下面是创建buffer的方法。

<div class="cnblogs_code">
<pre><span style="color: #008080;"> 1</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;summary&gt;</span>
<span style="color: #008080;"> 2</span>     <span style="color: #808080;">///</span><span style="color: #008000;"> Creates a </span><span style="color: #808080;">&lt;see cref="VertexAttributeBufferPtr"/&gt;</span><span style="color: #008000;"> object(actually an array) directly in server side(GPU) without initializing its value.
</span><span style="color: #008080;"> 3</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;/summary&gt;</span>
<span style="color: #008080;"> 4</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;param name="elementType"&gt;</span><span style="color: #008000;">element's type of this 'array'.</span><span style="color: #808080;">&lt;/param&gt;</span>
<span style="color: #008080;"> 5</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;param name="length"&gt;</span><span style="color: #008000;">How many elements are there?</span><span style="color: #808080;">&lt;/param&gt;</span>
<span style="color: #008080;"> 6</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;param name="config"&gt;</span><span style="color: #008000;">mapping to vertex shader's 'in' type.</span><span style="color: #808080;">&lt;/param&gt;</span>
<span style="color: #008080;"> 7</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;param name="usage"&gt;&lt;/param&gt;</span>
<span style="color: #008080;"> 8</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;param name="varNameInVertexShader"&gt;</span><span style="color: #008000;">mapping to vertex shader's 'in' name.</span><span style="color: #808080;">&lt;/param&gt;</span>
<span style="color: #008080;"> 9</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;param name="instanceDivisor"&gt;&lt;/param&gt;</span>
<span style="color: #008080;">10</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;param name="patchVertexes"&gt;&lt;/param&gt;</span>
<span style="color: #008080;">11</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;returns&gt;&lt;/returns&gt;</span>
<span style="color: #008080;">12</span>     <span style="color: #0000ff;">public</span> <span style="color: #0000ff;">static</span> VertexAttributeBufferPtr Create(Type elementType, <span style="color: #0000ff;">int</span> length, VertexAttributeConfig config, BufferUsage usage, <span style="color: #0000ff;">string</span> varNameInVertexShader, <span style="color: #0000ff;">uint</span> instanceDivisor = <span style="color: #800080;">0</span>, <span style="color: #0000ff;">int</span> patchVertexes = <span style="color: #800080;">0</span><span style="color: #000000;">)
</span><span style="color: #008080;">13</span> <span style="color: #000000;">    {
</span><span style="color: #008080;">14</span>         <span style="color: #0000ff;">if</span> (!elementType.IsValueType) { <span style="color: #0000ff;">throw</span> <span style="color: #0000ff;">new</span> ArgumentException(<span style="color: #0000ff;">string</span>.Format(<span style="color: #800000;">"</span><span style="color: #800000;">{0} must be a value type!</span><span style="color: #800000;">"</span><span style="color: #000000;">, elementType)); }
</span><span style="color: #008080;">15</span> 
<span style="color: #008080;">16</span>         <span style="color: #0000ff;">int</span> byteLength = Marshal.SizeOf(elementType) *<span style="color: #000000;"> length;
</span><span style="color: #008080;">17</span>         <span style="color: #0000ff;">uint</span>[] buffers = <span style="color: #0000ff;">new</span> <span style="color: #0000ff;">uint</span>[<span style="color: #800080;">1</span><span style="color: #000000;">];
</span><span style="color: #008080;">18</span>         glGenBuffers(<span style="color: #800080;">1</span><span style="color: #000000;">, buffers);
</span><span style="color: #008080;">19</span>         <span style="color: #0000ff;">const</span> <span style="color: #0000ff;">uint</span> target =<span style="color: #000000;"> OpenGL.GL_ARRAY_BUFFER;
</span><span style="color: #008080;">20</span>         glBindBuffer(target, buffers[<span style="color: #800080;">0</span><span style="color: #000000;">]);
</span><span style="color: #008080;">21</span>         glBufferData(target, byteLength, IntPtr.Zero, (<span style="color: #0000ff;">uint</span><span style="color: #000000;">)usage);
</span><span style="color: #008080;">22</span>         glBindBuffer(target, <span style="color: #800080;">0</span><span style="color: #000000;">);
</span><span style="color: #008080;">23</span> 
<span style="color: #008080;">24</span>         <span style="color: #0000ff;">var</span> bufferPtr = <span style="color: #0000ff;">new</span><span style="color: #000000;"> VertexAttributeBufferPtr(
</span><span style="color: #008080;">25</span>             varNameInVertexShader, buffers[<span style="color: #800080;">0</span><span style="color: #000000;">], config, length, byteLength, instanceDivisor, patchVertexes);
</span><span style="color: #008080;">26</span> 
<span style="color: #008080;">27</span>         <span style="color: #0000ff;">return</span><span style="color: #000000;"> bufferPtr;
</span><span style="color: #008080;">28</span>     }</pre>
</div>

使用这样的方式创建了buffer，之后在初始化数据时，就得用glMapBuffer/glUnmapBuffer了。

<div class="cnblogs_code">
<pre><span style="color: #008080;"> 1</span>     <span style="color: #0000ff;">int</span> length = <span style="color: #0000ff;">this</span><span style="color: #000000;">.model.positions.Length;
</span><span style="color: #008080;"> 2</span>     <span style="color: #008000;">//</span><span style="color: #008000;"> 创建buffer</span>
<span style="color: #008080;"> 3</span>     VertexAttributeBufferPtr buffer = VertexAttributeBufferPtr.Create(<span style="color: #0000ff;">typeof</span><span style="color: #000000;">(vec3), length, VertexAttributeConfig.Vec3, BufferUsage.StaticDraw, varNameInShader);
</span><span style="color: #008080;"> 4</span>     <span style="color: #0000ff;">unsafe</span>
<span style="color: #008080;"> 5</span> <span style="color: #000000;">    {
</span><span style="color: #008080;"> 6</span>         IntPtr pointer = buffer.MapBuffer(MapBufferAccess.WriteOnly);<span style="color: #008000;">//</span><span style="color: #008000;"> 获取指针</span>
<span style="color: #008080;"> 7</span>         <span style="color: #0000ff;">var</span> array = (vec3*)pointer.ToPointer();<span style="color: #008000;">//</span><span style="color: #008000;"> 强制类型转换
</span><span style="color: #008080;"> 8</span>         <span style="color: #008000;">//</span><span style="color: #008000;"> 初始化数据</span>
<span style="color: #008080;"> 9</span>         <span style="color: #0000ff;">for</span> (<span style="color: #0000ff;">int</span> i = <span style="color: #800080;">0</span>; i &lt; length; i++<span style="color: #000000;">)
</span><span style="color: #008080;">10</span> <span style="color: #000000;">        {
</span><span style="color: #008080;">11</span>             array[i] = <span style="color: #0000ff;">this</span><span style="color: #000000;">.model.positions[i];
</span><span style="color: #008080;">12</span> <span style="color: #000000;">        }
</span><span style="color: #008080;">13</span>         buffer.UnmapBuffer();<span style="color: #008000;">//</span><span style="color: #008000;"> 完成，上传到GPU端。</span>
<span style="color: #008080;">14</span>     }</pre>
</div>

对比来看，在内存上，新的方式省略了在CPU端申请非托管数组的开销；在代码上，新的方式也省去了对&nbsp;<span class="cnblogs_code">VertexAttributeBuffer&lt;vec3&gt;</span>&nbsp;对象的使用（&nbsp;<span class="cnblogs_code">VertexAttributeBuffer&lt;vec3&gt;</span>&nbsp;类型完全可以不用了）。

# 索引buffer

## OneIndexBufferPtr

对于使用&nbsp;<span class="cnblogs_code">glDrawElements()</span>&nbsp;的索引对象，创建索引buffer就与上面雷同了。

<div class="cnblogs_code">
<pre><span style="color: #008080;"> 1</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;summary&gt;</span>
<span style="color: #008080;"> 2</span>     <span style="color: #808080;">///</span><span style="color: #008000;"> Creates a </span><span style="color: #808080;">&lt;see cref="OneIndexBufferPtr"/&gt;</span><span style="color: #008000;"> object directly in server side(GPU) without initializing its value.
</span><span style="color: #008080;"> 3</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;/summary&gt;</span>
<span style="color: #008080;"> 4</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;param name="byteLength"&gt;&lt;/param&gt;</span>
<span style="color: #008080;"> 5</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;param name="usage"&gt;&lt;/param&gt;</span>
<span style="color: #008080;"> 6</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;param name="mode"&gt;&lt;/param&gt;</span>
<span style="color: #008080;"> 7</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;param name="type"&gt;&lt;/param&gt;</span>
<span style="color: #008080;"> 8</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;param name="length"&gt;&lt;/param&gt;</span>
<span style="color: #008080;"> 9</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;returns&gt;&lt;/returns&gt;</span>
<span style="color: #008080;">10</span>     <span style="color: #0000ff;">public</span> <span style="color: #0000ff;">static</span> OneIndexBufferPtr Create(<span style="color: #0000ff;">int</span> byteLength, BufferUsage usage, DrawMode mode, IndexElementType type, <span style="color: #0000ff;">int</span><span style="color: #000000;"> length)
</span><span style="color: #008080;">11</span> <span style="color: #000000;">    {
</span><span style="color: #008080;">12</span>         <span style="color: #0000ff;">uint</span>[] buffers = <span style="color: #0000ff;">new</span> <span style="color: #0000ff;">uint</span>[<span style="color: #800080;">1</span><span style="color: #000000;">];
</span><span style="color: #008080;">13</span>         glGenBuffers(<span style="color: #800080;">1</span><span style="color: #000000;">, buffers);
</span><span style="color: #008080;">14</span>         <span style="color: #0000ff;">const</span> <span style="color: #0000ff;">uint</span> target =<span style="color: #000000;"> OpenGL.GL_ELEMENT_ARRAY_BUFFER;
</span><span style="color: #008080;">15</span>         glBindBuffer(target, buffers[<span style="color: #800080;">0</span><span style="color: #000000;">]);
</span><span style="color: #008080;">16</span>         glBufferData(target, byteLength, IntPtr.Zero, (<span style="color: #0000ff;">uint</span><span style="color: #000000;">)usage);
</span><span style="color: #008080;">17</span>         glBindBuffer(target, <span style="color: #800080;">0</span><span style="color: #000000;">);
</span><span style="color: #008080;">18</span> 
<span style="color: #008080;">19</span>         <span style="color: #0000ff;">var</span> bufferPtr = <span style="color: #0000ff;">new</span><span style="color: #000000;"> OneIndexBufferPtr(
</span><span style="color: #008080;">20</span>              buffers[<span style="color: #800080;">0</span><span style="color: #000000;">], mode, type, length, byteLength);
</span><span style="color: #008080;">21</span> 
<span style="color: #008080;">22</span>         <span style="color: #0000ff;">return</span><span style="color: #000000;"> bufferPtr;
</span><span style="color: #008080;">23</span>     }</pre>
</div>

## ZeroIndexBufferPtr

对于使用&nbsp;<span class="cnblogs_code">glDrawArrays()</span>&nbsp;的索引，则更简单。

<div class="cnblogs_code">
<pre><span style="color: #008080;"> 1</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;summary&gt;</span>
<span style="color: #008080;"> 2</span>     <span style="color: #808080;">///</span><span style="color: #008000;"> Creates a </span><span style="color: #808080;">&lt;see cref="ZeroIndexBufferPtr"/&gt;</span><span style="color: #008000;"> object directly in server side(GPU) without initializing its value.
</span><span style="color: #008080;"> 3</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;/summary&gt;</span>
<span style="color: #008080;"> 4</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;param name="mode"&gt;&lt;/param&gt;</span>
<span style="color: #008080;"> 5</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;param name="firstVertex"&gt;&lt;/param&gt;</span>
<span style="color: #008080;"> 6</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;param name="vertexCount"&gt;&lt;/param&gt;</span>
<span style="color: #008080;"> 7</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;returns&gt;&lt;/returns&gt;</span>
<span style="color: #008080;"> 8</span>     <span style="color: #0000ff;">public</span> <span style="color: #0000ff;">static</span> ZeroIndexBufferPtr Create(DrawMode mode, <span style="color: #0000ff;">int</span> firstVertex, <span style="color: #0000ff;">int</span><span style="color: #000000;"> vertexCount)
</span><span style="color: #008080;"> 9</span> <span style="color: #000000;">    {
</span><span style="color: #008080;">10</span>         ZeroIndexBufferPtr bufferPtr = <span style="color: #0000ff;">new</span><span style="color: #000000;"> ZeroIndexBufferPtr(
</span><span style="color: #008080;">11</span> <span style="color: #000000;">         mode, firstVertex, vertexCount);
</span><span style="color: #008080;">12</span> 
<span style="color: #008080;">13</span>         <span style="color: #0000ff;">return</span><span style="color: #000000;"> bufferPtr;
</span><span style="color: #008080;">14</span>     }</pre>
</div>

使用方法也与上面雷同。

# 独立buffer

对于AtomicCounterBuffer、PixelPackBuffer、PixelUnpackBuffer、ShaderStorageBuffer、TextureBuffer、UniformBuffer这些，我统称为IndependentBuffer。他们当然也可以用新方法创建和使用。

<div class="cnblogs_code" onclick="cnblogs_code_show('debff95a-4080-4cf5-adae-d70ef56805b7')">![](http://images.cnblogs.com/OutliningIndicators/ContractedBlock.gif)![](http://images.cnblogs.com/OutliningIndicators/ExpandedBlockStart.gif)
<div id="cnblogs_code_open_debff95a-4080-4cf5-adae-d70ef56805b7" class="cnblogs_code_hide">
<pre><span style="color: #008080;"> 1</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;summary&gt;</span>
<span style="color: #008080;"> 2</span>     <span style="color: #808080;">///</span><span style="color: #008000;"> Creates a sub-type of </span><span style="color: #808080;">&lt;see cref="IndependentBufferPtr"/&gt;</span><span style="color: #008000;"> object directly in server side(GPU) without initializing its value.
</span><span style="color: #008080;"> 3</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;/summary&gt;</span>
<span style="color: #008080;"> 4</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;param name="target"&gt;&lt;/param&gt;</span>
<span style="color: #008080;"> 5</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;param name="byteLength"&gt;&lt;/param&gt;</span>
<span style="color: #008080;"> 6</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;param name="usage"&gt;&lt;/param&gt;</span>
<span style="color: #008080;"> 7</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;param name="length"&gt;&lt;/param&gt;</span>
<span style="color: #008080;"> 8</span>     <span style="color: #808080;">///</span> <span style="color: #808080;">&lt;returns&gt;&lt;/returns&gt;</span>
<span style="color: #008080;"> 9</span>     <span style="color: #0000ff;">public</span> <span style="color: #0000ff;">static</span> IndependentBufferPtr Create(IndependentBufferTarget target, <span style="color: #0000ff;">int</span> byteLength, BufferUsage usage, <span style="color: #0000ff;">int</span><span style="color: #000000;"> length)
</span><span style="color: #008080;">10</span> <span style="color: #000000;">    {
</span><span style="color: #008080;">11</span>         <span style="color: #0000ff;">uint</span> bufferTarget = <span style="color: #800080;">0</span><span style="color: #000000;">;
</span><span style="color: #008080;">12</span>         <span style="color: #0000ff;">switch</span><span style="color: #000000;"> (target)
</span><span style="color: #008080;">13</span> <span style="color: #000000;">        {
</span><span style="color: #008080;">14</span>             <span style="color: #0000ff;">case</span><span style="color: #000000;"> IndependentBufferTarget.AtomicCounterBuffer:
</span><span style="color: #008080;">15</span>                 bufferTarget =<span style="color: #000000;"> OpenGL.GL_ATOMIC_COUNTER_BUFFER;
</span><span style="color: #008080;">16</span>                 <span style="color: #0000ff;">break</span><span style="color: #000000;">;
</span><span style="color: #008080;">17</span> 
<span style="color: #008080;">18</span>             <span style="color: #0000ff;">case</span><span style="color: #000000;"> IndependentBufferTarget.PixelPackBuffer:
</span><span style="color: #008080;">19</span>                 bufferTarget =<span style="color: #000000;"> OpenGL.GL_PIXEL_PACK_BUFFER;
</span><span style="color: #008080;">20</span>                 <span style="color: #0000ff;">break</span><span style="color: #000000;">;
</span><span style="color: #008080;">21</span> 
<span style="color: #008080;">22</span>             <span style="color: #0000ff;">case</span><span style="color: #000000;"> IndependentBufferTarget.PixelUnpackBuffer:
</span><span style="color: #008080;">23</span>                 bufferTarget =<span style="color: #000000;"> OpenGL.GL_PIXEL_UNPACK_BUFFER;
</span><span style="color: #008080;">24</span>                 <span style="color: #0000ff;">break</span><span style="color: #000000;">;
</span><span style="color: #008080;">25</span> 
<span style="color: #008080;">26</span>             <span style="color: #0000ff;">case</span><span style="color: #000000;"> IndependentBufferTarget.ShaderStorageBuffer:
</span><span style="color: #008080;">27</span>                 bufferTarget =<span style="color: #000000;"> OpenGL.GL_SHADER_STORAGE_BUFFER;
</span><span style="color: #008080;">28</span>                 <span style="color: #0000ff;">break</span><span style="color: #000000;">;
</span><span style="color: #008080;">29</span> 
<span style="color: #008080;">30</span>             <span style="color: #0000ff;">case</span><span style="color: #000000;"> IndependentBufferTarget.TextureBuffer:
</span><span style="color: #008080;">31</span>                 bufferTarget =<span style="color: #000000;"> OpenGL.GL_TEXTURE_BUFFER;
</span><span style="color: #008080;">32</span>                 <span style="color: #0000ff;">break</span><span style="color: #000000;">;
</span><span style="color: #008080;">33</span> 
<span style="color: #008080;">34</span>             <span style="color: #0000ff;">case</span><span style="color: #000000;"> IndependentBufferTarget.UniformBuffer:
</span><span style="color: #008080;">35</span>                 bufferTarget =<span style="color: #000000;"> OpenGL.GL_UNIFORM_BUFFER;
</span><span style="color: #008080;">36</span>                 <span style="color: #0000ff;">break</span><span style="color: #000000;">;
</span><span style="color: #008080;">37</span> 
<span style="color: #008080;">38</span>             <span style="color: #0000ff;">default</span><span style="color: #000000;">:
</span><span style="color: #008080;">39</span>                 <span style="color: #0000ff;">throw</span> <span style="color: #0000ff;">new</span><span style="color: #000000;"> NotImplementedException();
</span><span style="color: #008080;">40</span> <span style="color: #000000;">        }
</span><span style="color: #008080;">41</span> 
<span style="color: #008080;">42</span>         <span style="color: #0000ff;">uint</span>[] buffers = <span style="color: #0000ff;">new</span> <span style="color: #0000ff;">uint</span>[<span style="color: #800080;">1</span><span style="color: #000000;">];
</span><span style="color: #008080;">43</span>         glGenBuffers(<span style="color: #800080;">1</span><span style="color: #000000;">, buffers);
</span><span style="color: #008080;">44</span>         glBindBuffer(bufferTarget, buffers[<span style="color: #800080;">0</span><span style="color: #000000;">]);
</span><span style="color: #008080;">45</span>         glBufferData(bufferTarget, byteLength, IntPtr.Zero, (<span style="color: #0000ff;">uint</span><span style="color: #000000;">)usage);
</span><span style="color: #008080;">46</span>         glBindBuffer(bufferTarget, <span style="color: #800080;">0</span><span style="color: #000000;">);
</span><span style="color: #008080;">47</span> 
<span style="color: #008080;">48</span> <span style="color: #000000;">        IndependentBufferPtr bufferPtr;
</span><span style="color: #008080;">49</span>         <span style="color: #0000ff;">switch</span><span style="color: #000000;"> (target)
</span><span style="color: #008080;">50</span> <span style="color: #000000;">        {
</span><span style="color: #008080;">51</span>             <span style="color: #0000ff;">case</span><span style="color: #000000;"> IndependentBufferTarget.AtomicCounterBuffer:
</span><span style="color: #008080;">52</span>                 bufferPtr = <span style="color: #0000ff;">new</span> AtomicCounterBufferPtr(buffers[<span style="color: #800080;">0</span><span style="color: #000000;">], length, byteLength);
</span><span style="color: #008080;">53</span>                 <span style="color: #0000ff;">break</span><span style="color: #000000;">;
</span><span style="color: #008080;">54</span> 
<span style="color: #008080;">55</span>             <span style="color: #0000ff;">case</span><span style="color: #000000;"> IndependentBufferTarget.PixelPackBuffer:
</span><span style="color: #008080;">56</span>                 bufferPtr = <span style="color: #0000ff;">new</span> PixelPackBufferPtr(buffers[<span style="color: #800080;">0</span><span style="color: #000000;">], length, byteLength);
</span><span style="color: #008080;">57</span>                 <span style="color: #0000ff;">break</span><span style="color: #000000;">;
</span><span style="color: #008080;">58</span> 
<span style="color: #008080;">59</span>             <span style="color: #0000ff;">case</span><span style="color: #000000;"> IndependentBufferTarget.PixelUnpackBuffer:
</span><span style="color: #008080;">60</span>                 bufferPtr = <span style="color: #0000ff;">new</span> PixelUnpackBufferPtr(buffers[<span style="color: #800080;">0</span><span style="color: #000000;">], length, byteLength);
</span><span style="color: #008080;">61</span>                 <span style="color: #0000ff;">break</span><span style="color: #000000;">;
</span><span style="color: #008080;">62</span> 
<span style="color: #008080;">63</span>             <span style="color: #0000ff;">case</span><span style="color: #000000;"> IndependentBufferTarget.ShaderStorageBuffer:
</span><span style="color: #008080;">64</span>                 bufferPtr = <span style="color: #0000ff;">new</span> ShaderStorageBufferPtr(buffers[<span style="color: #800080;">0</span><span style="color: #000000;">], length, byteLength);
</span><span style="color: #008080;">65</span>                 <span style="color: #0000ff;">break</span><span style="color: #000000;">;
</span><span style="color: #008080;">66</span> 
<span style="color: #008080;">67</span>             <span style="color: #0000ff;">case</span><span style="color: #000000;"> IndependentBufferTarget.TextureBuffer:
</span><span style="color: #008080;">68</span>                 bufferPtr = <span style="color: #0000ff;">new</span> TextureBufferPtr(buffers[<span style="color: #800080;">0</span><span style="color: #000000;">], length, byteLength);
</span><span style="color: #008080;">69</span>                 <span style="color: #0000ff;">break</span><span style="color: #000000;">;
</span><span style="color: #008080;">70</span> 
<span style="color: #008080;">71</span>             <span style="color: #0000ff;">case</span><span style="color: #000000;"> IndependentBufferTarget.UniformBuffer:
</span><span style="color: #008080;">72</span>                 bufferPtr = <span style="color: #0000ff;">new</span> UniformBufferPtr(buffers[<span style="color: #800080;">0</span><span style="color: #000000;">], length, byteLength);
</span><span style="color: #008080;">73</span>                 <span style="color: #0000ff;">break</span><span style="color: #000000;">;
</span><span style="color: #008080;">74</span> 
<span style="color: #008080;">75</span>             <span style="color: #0000ff;">default</span><span style="color: #000000;">:
</span><span style="color: #008080;">76</span>                 <span style="color: #0000ff;">throw</span> <span style="color: #0000ff;">new</span><span style="color: #000000;"> NotImplementedException();
</span><span style="color: #008080;">77</span> <span style="color: #000000;">        }
</span><span style="color: #008080;">78</span> 
<span style="color: #008080;">79</span>         <span style="color: #0000ff;">return</span><span style="color: #000000;"> bufferPtr;
</span><span style="color: #008080;">80</span>     }</pre>
</div>
<span class="cnblogs_code_collapse">public static IndependentBufferPtr Create(IndependentBufferTarget target, int byteLength, BufferUsage usage, int length)</span></div>

# 总结

现在CSharpGL已经有点深度，所以笔记很难写出让人直接就能眼前一亮的感觉了。

目前CSharpGL中已经涵盖了我所知的所有OpenGL知识点。下一步就是精心读书，继续深挖。

&nbsp;