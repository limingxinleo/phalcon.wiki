## 多库单表设计

[例子仓库](https://github.com/limingxinleo/service-demo-order)

## 设计思路
Phalcon单模型对应多表的支持并不友好，故继续使用单模型对应单表的结构

1. 利用phalcon生成对应模型
2. 完善基类方法getInstance和重写getSchema方法
~~~php
<?php
// +----------------------------------------------------------------------
// | Model基类 [ WE CAN DO IT JUST THINK IT ]
// +----------------------------------------------------------------------
// | Copyright (c) 2016-2017 limingxinleo All rights reserved.
// +----------------------------------------------------------------------
// | Author: limx <715557344@qq.com> <http://www.lmx0536.cn>
// +----------------------------------------------------------------------
namespace App\Models;
use App\Common\CodeException;
use App\Common\Enums\ErrorCode;
use App\Common\Validator\Database\ConfigValidator;
use Phalcon\Mvc\Model\Behavior\SoftDelete;
use Phalcon\Text;
use Xin\Phalcon\Logger\Sys as LogSys;
use App\Core\Mvc\Model as BaseModel;
abstract class Model extends BaseModel
{
    const DELETED = 1;
    const NOT_DELETED = 0;
    /**
     * Initialize method for model.
     */
    public function initialize()
    {
        // Sets if a model must use dynamic update instead of the all-field update
        $this->useDynamicUpdate(true);
        // 增加Soft Delete
        $this->addBehavior(
            new SoftDelete(
                [
                    'field' => 'is_deleted',
                    'value' => static::DELETED,
                ]
            )
        );
    }
    /**
     * @desc   获取Model
     * @author limx
     * @param array $config
     * @return static
     * @throws CodeException
     */
    public static function getInstance($config = [])
    {
        $validator = new ConfigValidator();
        if ($validator->validate($config)->valid()) {
            throw new CodeException(ErrorCode::$ENUM_SERVICE_DB_INIT_ERROR, $validator->getErrorMessage());
        }
        $id = $validator->getValue('id');
        $user_id = $validator->getValue('user_id');
        $schema_id = get_schema_id($id, $user_id);
        $className = 'Model' . $schema_id;
        $class = sprintf("%s\\%s", get_called_class(), $className);
        return new $class;
    }
    public function getSchema()
    {
        throw new CodeException(ErrorCode::$ENUM_MODEL_SCHEMA_MUST_REWRITE);
    }
    public function beforeCreate()
    {
        $this->created_at = date('Y-m-d H:i:s');
        $this->updated_at = date('Y-m-d H:i:s');
    }
    public function beforeUpdate()
    {
        $this->updated_at = date('Y-m-d H:i:s');
    }
    /**
     * @desc   验证失败之后的事件
     * @author limx
     */
    public function onValidationFails()
    {
        $logger = di('logger')->getLogger('sql', LogSys::LOG_ADAPTER_FILE);
        $class = get_class($this);
        foreach ($this->getMessages() as $message) {
            $logger->error(sprintf("\n模型:%s\n错误信息:%s\n\n", $class, $message->getMessage()));
        }
    }
}
~~~
3. 增加测试模型Order
~~~php
<?php
namespace App\Models;
class Order extends Model
{
    /**
     *
     * @var integer
     * @Primary
     * @Column(type="integer", length=20, nullable=false)
     */
    public $id;
    /**
     *
     * @var integer
     * @Column(type="integer", length=20, nullable=false)
     */
    public $user_id;
    /**
     *
     * @var integer
     * @Column(type="integer", length=10, nullable=false)
     */
    public $total_fee;
    /**
     *
     * @var integer
     * @Column(type="integer", length=4, nullable=false)
     */
    public $status;
    /**
     *
     * @var integer
     * @Column(type="integer", length=4, nullable=false)
     */
    public $is_deleted;
    /**
     *
     * @var string
     * @Column(type="string", nullable=true)
     */
    public $created_at;
    /**
     *
     * @var string
     * @Column(type="string", nullable=true)
     */
    public $updated_at;
    /**
     * Initialize method for model.
     */
    public function initialize()
    {
        $this->setSource("order");
        parent::initialize();
    }
    /**
     * Allows to query a set of records that match the specified conditions
     *
     * @param mixed $parameters
     * @return Order[]|Order|\Phalcon\Mvc\Model\ResultSetInterface
     */
    public static function find($parameters = null)
    {
        return parent::find($parameters);
    }
    /**
     * Allows to query the first record that match the specified conditions
     *
     * @param mixed $parameters
     * @return Order|\Phalcon\Mvc\Model\ResultInterface
     */
    public static function findFirst($parameters = null)
    {
        return parent::findFirst($parameters);
    }
    /**
     * Returns table name mapped in the model.
     *
     * @return string
     */
    public function getSource()
    {
        return 'order';
    }
}
~~~
4. 增加订单多库模型生成脚本
~~~php
<?php
namespace App\Tasks\Make;
use App\Common\Enums\AppCode;
use App\Tasks\Task;
use Xin\Cli\Color;
use Xin\Support\File;
class OrderTask extends Task
{
    public function mainAction()
    {
        $template = $this->getTemplate();
        for ($i = 0; $i < 8; $i++) {
            $dir = 'Order';
            $class = 'Model' . $i;
            $schema = sprintf(AppCode::DB_ORDER_SUFFIX, $i);
            $result = str_replace('%CLASS%', $class, $template);
            $result = str_replace('%SCHEMA%', $schema, $result);
            $path = APP_PATH . '/models/' . $dir;
            if (!is_dir($path)) {
                File::getInstance()->makeDirectory($path);
            }
            file_put_contents($path . "/{$class}.php", $result);
        }
        echo Color::success('模型创建成功') . PHP_EOL;
    }
    public function getTemplate()
    {
        return "<?php
namespace App\Models\Order;
use App\Models\Order as OrderBase;
use App\Models\OrderInfo\%CLASS% as OrderInfo;
class %CLASS% extends OrderBase {
    
    public function getSchema()
    {
        return '%SCHEMA%';
    }
    
    public function initialize()
    {
        \$this->hasOne('id', OrderInfo::class, 'id', ['alias' => 'info', 'reusable' => true]);
        parent::initialize();
    }
    
}";
    }
}
~~~
5. 生成对应的多库模型
~~~php

<?php
namespace App\Models\Order;
use App\Models\Order as OrderBase;
use App\Models\OrderInfo\Model0 as OrderInfo;
class Model0 extends OrderBase
{
    public function getSchema()
    {
        return 'order_0';
    }
    
    public function initialize()
    {
        $this->hasOne('id', OrderInfo::class, 'id', ['alias' => 'info', 'reusable' => true]);
        parent::initialize();
    }
}
~~~