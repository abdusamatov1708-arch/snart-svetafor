# snart-svetafor
/**
 * Loyiha: Aqlli Svetofor va Yo'l qoidasi
 * Mavzu: if, else if, else shart operatorlari
 */

// O'zgaruvchilarni e'lon qilish (let va const ishlatildi)
const trafficLight = "sariq"; // "qizil", "sariq", "yashil" yoki boshqa rang
let carSpeed = 60;            // Mashina tezligi (km/soat)

// Asosiy shart operatorlari bloki
if (trafficLight === "qizil") {
    if (carSpeed === 0) {
        console.log("To'g'ri, to'xtab turibsiz.");
    } else {
        console.log("Taqiqlangan! Sizga jarima yozildi!");
    }
} 
else if (trafficLight === "sariq") {
    if (carSpeed > 50) {
        console.log("Tezlikni kamaytiring va to'xtashga tayyorlaning!");
    } else {
        console.log("To'xtab kuting.");
    }
} 
else if (trafficLight === "yashil") {
    console.log("Yo'lingiz ochiq, xavfsiz harakatlaning!");
} 
else {
    console.log("Svetofor buzilgan, tartibga soluvchiga qarang!");
}
