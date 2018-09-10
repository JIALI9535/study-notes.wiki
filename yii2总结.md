
***
   一些常用的yii2的用法总结
***

* 数据库

* * 分库


* 小部件
GridView 结合model一起，实现代码如下：
```php 
       Html::a($model[$column->attribute], '#',['data-toggle' => 'modal', 
      'data-target' => '#reply','data-data' => Json::encode($model), 'data-action' => 'view',
      'class' => 'center-block', 'style' => 'width:180px']);
```
```php
   <div class="modal fade" id="reply" tabindex="-1" role="dialog" aria-labelledby="myContentModalLabel" aria-hidden="true">
    <div class="modal-dialog">
        <div class="modal-content">
            <div class="modal-header">
                <button type="button" class="close reply-close" data-dismiss="modal" aria-hidden="true">&times;</button>
                <h4 class="modal-title" id="myContentModalLabel">回复框</h4>
            </div>
            <form>
                <div class="modal-body">
                    <div class="form-group">
                        <label>玩家标题：</label>
                        <span class="question-title"> </span>
                    </div>
                    <div class="form-group">
                        <label>玩家内容：</label>
                        <span class="question-content"> </span>
                    </div>
                    <div class="form-group">
                        <label>回复的标题：</label>
                        <input id="reply_title" name="title" class="form-control" type="text" >
                    </div>
                    <div class="form-group">
                        <label>回复的内容：</label>
                        <textarea id="reply_content" name="reply_content" class="form-control " rows="8"></textarea>
                    </div>
                </div>

            <div class="modal-footer">
<!--                <button type="button" class="btn btn-default" data-dismiss="modal">关闭</button>-->
                <button id="reply-player" type="button" class="btn btn-primary">确认回复</button>
            </div>
            </form>
        </div><!-- /.modal-content -->
    </div><!-- /.modal -->
</div>
```

* 后台设计的常用的小函数