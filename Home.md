

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <form action="prviProvera.php" method="POST">
        Satnica <input type="number" name="satnica" id="satnica" placeholder="Unesite satnicu" step="100"><br><br>
        Datum početka <input type="date" name="datumPocetka"><br><br>
        Datum kraja <input type="date" name="datumKraja"><br><br>
        <button type="submit" name="dugme">Izračunaj zaradu</button><br>
    </form>

    <?php
        if(isset($_POST["dugme"])){
            if(isset($_POST["satnica"]) && isset($_POST["datumPocetka"]) && isset($_POST["datumKraja"])){
                $satnica=$_POST["satnica"];
                $pocetak=$_POST["datumPocetka"];
                $kraj=$_POST["datumKraja"];
                if(date_create($pocetak)<=date_create($kraj)){
                    setcookie("satnica",$satnica,time()+60,"/");
                    setcookie("pocetak",$pocetak,time()+60,"/");
                    setcookie("kraj",$kraj,time()+60,"/");
                    echo "Cookies su postavljeni.";
                }
                else{
                    echo "Datum pocetka mora biti pre datuma kraja";
                }
                
                
            }
            else{
                echo "Niste popunili sva polja";
            }
        }
    ?>

</body>
</html>

PRVI PROVER 
    <?php
        if(isset($_COOKIE["satnica"]) && isset($_COOKIE["satnica"]) && isset($_COOKIE["kraj"])){
            $satnica=$_COOKIE["satnica"];
            $pocetak=$_COOKIE["pocetak"];
            $kraj=$_COOKIE["kraj"]; 
            $pocetakDatum=date_create($pocetak);
            $krajDatum=date_create($kraj);

            $brojRadnihDana=0;
            while($pocetakDatum<=$krajDatum){
                $danUNedelji=$pocetakDatum->format("N");
                if($danUNedelji<=5){
                    $brojRadnihDana++;
                }
                $pocetakDatum->modify("+1 day");
            }
            $zarada=$brojRadnihDana*$satnica*8;
            echo "Zarada za ".$brojRadnihDana." radnih dana je ".$zarada." dinara.";
        }
        else{
            echo "Kolacici ne postoje, idite na stranicu <a href='prvi.php'>Racunanje zarade</a>";
        }
        
        
    ?>


DRUGI

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <h1>Prijava na konkurs za master studije</h1>
    <form action="drugi.php" method="POST">
        Ime: <input type="text" name="ime"><br><br>
        Prezime: <input type="text" name="prezime"><br><br>
        Smer: <select name="smer" id="">
            <option value="RT">RT</option>
            <option value="NRT">NRT</option>
            <option value="IS">IS</option>
            <option value="ELITE">ELITE</option>
        </select><br><br>
        Prosek: <input type="text" name="prosek"><br><br>
        <button type="submit" name="dugme">Pošalji</button><br>
    </form>

<?php
    if(isset($_POST["dugme"])){
        if(!empty($_POST["ime"]) && !empty($_POST["prezime"]) && isset($_POST["smer"]) && !empty($_POST["prosek"])){
            $ime=$_POST["ime"];
            $prezime=$_POST["prezime"];
            $smer=$_POST["smer"];
            $prosek=$_POST["prosek"];
            
            $putanja="datoteke/prijava_master.txt";
            $fajl=fopen($putanja,"a");
            $stringZaUpis=$ime."#".$prezime."#".$smer."#".$prosek."\n";
            echo $stringZaUpis;
            fwrite($fajl,$stringZaUpis);
            fclose($fajl);
            header("Location: drugi2.php");
            exit;
            
        }
        else{
            echo "Popunite sva polja!";
        }
    }
?>

</body>
</html>

drugi provera 

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <?php
        if(file_exists("datoteke/prijava_master.txt")){
            $fajl=fopen("datoteke/prijava_master.txt","r");
            
            while(($red=fgets($fajl))!=NULL){
                $tmpNiz=explode("#",$red);
                echo "<div style='background-color:red; margin:5px; padding:10px; font-size:1.4rem;'>Ime: ".$tmpNiz[0].", Prezime: ".$tmpNiz[1].", Smer: ".$tmpNiz[2].", Prosek: ".$tmpNiz[3]."</div>";
            }
            fclose($fajl);
            echo "Vrati se na stranicu za popunjavanje <a href='drugi.php'>forme</a>";
        }
        else{
            echo "fajl ne postoji, idite na stranicu <a href='drugi.php'>Prijava studenata</a>";
        }
       
    ?>
</body>
</html>


TRECI

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <h1>Stranica za prijavu</h1>
    <form action="treci.php" method="POST">
        Ime: <input type="text" name="ime"><br><br>
        Prezime: <input type="text" name="prezime"><br><br>
        Lozinka: <input type="password" name="lozinka"><br><br>
        <button type="submit" name="dugme">Prijavi se</button>
    </form>

    <?php
        
        if(isset($_POST["dugme"])){
            if(!empty($_POST["ime"]) && !empty($_POST["prezime"]) && !empty($_POST["lozinka"])){
                session_start();
                $_SESSION["ime"]=$_POST["ime"];
                $_SESSION["prezime"]=$_POST["prezime"];
                $_SESSION["lozinka"]=$_POST["lozinka"];
                $_SESSION["brPoseta"]=0;
                header("Location: profil.php");
            }
            else{
                echo "Morate popuniti sva polja";
            }
        }
    ?>

</body>
</html>

PROFIL.php 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <form action="treci.php" method="POST">
    <?php
        session_start();
        include("funkcije.php");
        ispis();

        if(isset($_POST["odjava"])){
            session_destroy();
        }

    ?>
    <br><br>
    <button name="odjava">Odjavi se</button>
    </form>
    
</body>
</html>

funk za ispis
<?php
function ispis(){
    $ime=$_SESSION["ime"];
    $_SESSION["brPoseta"]++;
    
    echo "Dobrodošao/la, ".$ime."<br><br>";
    echo "Broj poseta: ".$_SESSION["brPoseta"];
}
?>

