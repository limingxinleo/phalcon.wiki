## Phalcon容易忽略的特性

- 当你更新数据想使用+1更新操作时，你可能需要以下操作
~~~php
<?php 
use Phalcon\Db\RawValue;

$model = new UserModel(1);
$model->count = new RawValue('count+1');
$model->save();
// 以上操作造成的SQL为 UPDATE user set count=count+1 WHERE id = 1;
~~~

- 使用Model的Relation时，关系模型需要复用
~~~php
<?php 
use ArticleModel;

class UserModel extends \Phalcon\Mvc\Model
{
    public function initialize()
    {
        $this->hasMany('id', ArticleModel::class, 'user_id',[
            'alias' => 'articles', // 别名
            'reusable' => true // 是否复用
        ]);
    }
}
$model = new UserModel(1);
$articles = $model->articles;
~~~