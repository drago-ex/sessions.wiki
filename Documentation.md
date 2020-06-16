**Service registration**
```
services:

	# using session outside the presenter
	- Drago\Http\ExtraSession(@Nette\Http\Session, 'namespace')
```

**An example of how to insert a value into sessions**
```php
$sessionSection = $this->session->getSessionSection();
$sessionSection->addValue = 'Value';
```

**Documentation:**

[https://doc.nette.org/en/3.0/sessions](https://doc.nette.org/en/3.0/sessions)
