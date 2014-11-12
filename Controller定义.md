# Controller定义方法

一个Controller有三个基本属性需要定义，定义的方式采用特定结构体成员+注释的形式完成，例如：


    type Controller struct {
	    goblet.Route  `/t`
	    goblet.Render `html=template`
	    goblet.Layout `detail`
    }

* 第一个特定结构体成员是goblet.Route匿名变量，他的注释是一个url path,标明这个router的url路径
* 第二个特定结构体成员是goblet.Render匿名变量，他的注释是一个标明该controller可以使用哪些渲染方式的选项，关于渲染方式的选项具体定义方式，参见[渲染方式](HTTP://../渲染方式)
* 第三个特定结构体成员是goblet.Layout匿名变量，他的注释是一个标明该controller使用哪个layout模板的模板名称