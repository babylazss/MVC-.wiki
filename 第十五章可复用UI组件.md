## 部分视图


为了实现可复用，部分视图应包含很少或没有逻辑功能的代码，保存在View/Shared文件夹下面，呈现部分视图：@Html.Partial();


### HtmlHelper扩展或自定义HtmlHelper

@Html.TextBoxAccessible("",@Model.FirstName)


    public static class HtmlHelperExtensions
    {
        public static HtmlString TextBoxAccessible(this HtmlHelper html, string id, string text)
        {
            return new HtmlString(html.Lable(id) + html.TextBox(id, text).tostring());
        }
    }














