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

- Model Eager Load
> composer require phalcon/incubator
> [官方文档](https://github.com/phalcon/incubator/tree/master/Library/Phalcon/Mvc/Model)

~~~php
<?php 
use ArticleModel;
use Phalcon\Mvc\Model\EagerLoadingTrait;

class UserModel extends \Phalcon\Mvc\Model
{
    use EagerLoadingTrait;
    
    public function initialize()
    {
        $this->hasMany('id', ArticleModel::class, 'user_id',[
            'alias' => 'articles', // 别名
            'reusable' => true // 是否复用
        ]);
    }
}

$user = UserModel::with(['articles'], [
    'conditions' => 'id IN (?,?)',
    'bind'=>[1,2]
]);
foreach ($user as $v) {
    foreach ($v->articles as $b) {
        // each article
    }
}
~~~