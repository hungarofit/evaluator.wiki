Welcome to Hungarofit evaluator wiki!

```php
$challenge = new Hungarofit\Evaluator\Challenge\Hungarofit4(Hungarofit\Evaluator\Gender::FEMALE(), 20);
$challenge->setAerobRun6min(1480)
    ->setJump(3.4)
    ->setSitup(42)
    ->setTorso(46)
    ->setPushup(36);
$points = $challenge->evaluate();
$rating = $challenge->rate();
echo $rating->getName();
```
