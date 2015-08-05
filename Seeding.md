Before you start to populate your database with translations you'll need to add languages to the locales table that you want to support. Below is an example seeder.

```php
<?php

use App\Locale;
use Illuminate\Database\Seeder;

class LocaleTableSeeder extends Seeder
{
	public function run()
	{
		$locales = ['en', 'sv', 'no'];

		foreach ($locales as $locale)
		{
			Locale::create(['id' => $locale]);
		}
	}
}
```