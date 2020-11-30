Javascript kood on selleks, et luua hamburgeri menüü, mobiili vaates, kui veebileht skaleeritakse suurusele 991px, menüü aktiveerub, skripti teine osa on on navigeerimisriba aktiivne link. Lisaks, et menüü oleks kerimise ajal kleepuv, liigub kerimisel kaasa. Ja pärast lingile vajutamist menüü kaob ja menüü saab kinni ja lahti võtta.

***


<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
<script>
   $(document).ready(function(){
       var bottom=$("header").outerHeight();
       var header=$("header").offset().top + bottom;
    $(window).scroll(function(){
         
        if($(window).width()>991){
        if($(window).scrollTop()>=header){
            $("header").addClass("sticky")
        }
        else{
         $("header").removeClass("sticky")	
        }
    }
    })
   
    $(".navbar ul li a").click(function(){
         $(".navbar ul li a").removeClass("active")
         $(this).addClass("active");
    })
   
   $(".ham-burger").click(function(){
       $(this).toggleClass("active")
       $(".navbar").toggleClass("open");
   })
   
   })
   
</script>