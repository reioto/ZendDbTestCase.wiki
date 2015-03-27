# ZendDbTestCase

## how to use

```php:fooTest.php
class fooTest extends \Zend\Db\TestCase 
{
    public function getDataSet()
    {
        return $this->createFlatXMLDataSet('sample.xml');
    }

    /**
     * @return array Zend\Db\Adapter\Adapter parameters
     * @see http://framework.zend.com/manual/current/en/modules/zend.db.adapter.html
     */
    protected function getDbConfig()
    {
        return array('username'=>'dbuser',
                     'password'=> 'dbpassword',
                     'dbname'=>'dbname',
                     'driver'=>'Pdo_Mysql'
                     );
    }

    public function testSample()
    {
        $this->assertEquals(true, true);
    }
}

```

## feature

The interface like Zend_Db(ZF1)

* insert($table, $params)
* update($table, $params, $where)

query func returns \PDO_Statement

`$stmt = $this->query($sql)`

