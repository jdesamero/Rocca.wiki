Welcome to the Rocca wiki!

Data Providers

* SQL Database (MySQL/MariaDB) ACID Compliant (InnoDB)
* XML, JSON, etc.
* API (Salesforce, Mailchimp, etc.)

Server Side (PHP)

* Model/Collection

Client Side

* Model/Collection

```php
<?php

// Rloc -> "Rocca Local" Namespace
$aCollection = Rloc_Some_DataProvider::getCollection( [ 'some_param' => ..., ... ] );

// $aCollection is an instance of Rloc_Some_Collection

// $oModel is an instance of Rloc_Some
$oModel = $aCollection->first();

$sName = $oModel->getName();

// Active record pattern, saves model data, logic provided by DataProvider class
$oModel
	->setName( 'My New Name' )
	->save()
;

// create new model from scratch, then save
$oModel = new Rloc_Some();
$oModel
	->setName( 'My Name' )
	->setBandColor( 'Red' )
;

// -- or --

$oModel->_setValues( [
	'name' => 'My Name',
	'band_color' => 'Red'
] );

$oModel->save();

// "id" is populated with MySQL database last inserted id
$iModelId = $oModel->getId();

```

PHP Layout/Service

```php
<?php

class Rloc_Layout_Home extends Rocca_App_Layout
{

	protected $_aParams = array();
	
	public function start() {
	
		$aSomeCollection =  ... ;
		$aOtherCollection =  ... ;
		
		$this
			->setParamSome( $aSomeCollection )
			->setParamOther( $aOtherCollection )
		;
	
		// -- or --
	
		$this->_setParam( [
			'some' => $aSomeCollection,
			'other' => $aOtherCollection
		] );
	}
	
	public function echoHeadLate() {
	
		// $this->_echoJson( $aSome )
		// $this->_getJson( $aSome ), convenience method for Rocca_Json::encode( $aSome )
		
		// $this->_echoParamsAsJson()
		// $this->_getParamsAsJson(), convenience method for $this->_getJson( $this->_aParams )
		
		?>
		<script type="text/javascript">
		
		var oParams = <?php $this->echoParamsAsJson(); ?>
		
		</script>
		<?php
	}

}



class Rloc_Service_Home extends Rocca_App_Service
{

	protected $_aParams = array();



}

```
