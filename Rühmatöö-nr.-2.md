[Home](https://github.com/aparm/oop-group-work/wiki)

[Rühmatöö nr. 1](https://github.com/aparm/oop-group-work/wiki/R%C3%BChmat%C3%B6%C3%B6-nr.-1)

## Klassid:

### Customer - see klass on klientide klass, kus on list, kus on kõik registreeritud klientid olemas

#### Meetodid

addPurchasesSum() - kõike tellimuste summa

updateDiscount() - allahindlus kliendile sõltuv summast

toString() - kliendi tabeli printimine aknasse Show clients

addCostumer() - uue registreeritud klienti lisamine

findCustomer() - kliendi otsimine, et allahindlust anda ja vajadusel arve emaili saada


### GUI - klass, mis kujutab kõik, mis on tehtud projektis

#### Meetodid

menu() - GUI peaaken, koos kõigete nuppudega

makeOrder() - aken, et teha uut tellimust

showOrders() - kõige eksisteerivate tellimuste näitamine

showWorkers() - kõige eksisteerivate töötajate näitamine

addWorker() - uue töötajate lisamine

showCustomers() - kõige eksisteerivate registreeritud kliendide näitamine

addCustomer() - uute kliendi lisamine

showProducts() - kõige eksisteerivate toote näitamine

addProduct() - uute toote lisamine

### Main - peameetod

#### Meetodid

GUI.menu() - GUI kävitamine

### Order - klass, kus toimuvad arvutused tellimustele

#### Meetodid

productsSum() - kõige toote summa

toString() -  tellimuste tabeli prindimine aknasse Show orders

addOrder() - uue tellimuste lisamine

### OrderWithCustomer - klass, kust me võtame andmed

#### Meetodid

getCustomer() - kui juba registreeritud klient tegi tellimust, tema andmete võtmine

### Product.Product - klass, kus asuvad tooted

#### Meetodid

addProduct() - uute toote lisamine

### Product_<Product_Name> - klassid, kus asuvad erineva tüübiga tooted

#### Meetodid

toString() - toote tabeli prindimine aknasse Show products

### Worker.Worker - klass, kus asuvad töötajad

#### Meetodid

toString() - töötajate tabeli prindimine aknasse Show workers

addWorker() - uue töötajate lisamine

### Worker_<Worker_Name> - klassid, kus asuvad erineva tüübiga töötajad

#### Meetodid

toString() - töötaja tabeli prindimine aknasse Show workers

## Tegemise protsess:

Sama, mis oli [Rühmatöö nr. 1](https://github.com/aparm/oop-group-work/wiki/R%C3%BChmat%C3%B6%C3%B6-nr.-1) -l.

## Rühmaliikme panus:

**Aleksei** - GUI kood, Customer kood, Order kood, Product.Product kood, Worker.Worker kood.

Tööaeg: 15 tundi

**Aleksander** - Main lihtsustamine, Worker.Worker ja Product.Product lihtsustamine, Product_<Product_name>, Worker_<Worker_Name>, README

Tööaeg: 10 tundi

**Koos** - Vea eemaldus, soovitused kuidas teha parem või lihtsustada

## Tegemise mured:

tbd

## Hinnang:

tbd

## Korrektne töötamine:

tbd