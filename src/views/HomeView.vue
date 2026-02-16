<script setup>
    import TheWelcome from '../components/TheWelcome.vue'
</script>

<template>
      <nav class="w-[1376px] h-[70px] bg-[#fe2722] ml-[255px] rounded-[8px] mt-[10px] flex items-center">
        <div class="p-[20px]" >
            <svg viewBox="0 0 140 30" xmlns="http://www.w3.org/2000/svg" class="RedHeader_Logo__logo__14jy7 w-[120px] h-[25px]"><path d="m8.574 2.99-8.87 21.045h3.16l2.106-5.01h10.38l2.036 5.01h3.256L11.83 2.99H8.574ZM6.081 16.26l4.037-10.173L14.22 16.26H6.081ZM36.352 24.066h13.706v-2.733H39.3v-6.44h10.301V12.1H39.301V5.784h10.757V2.99H36.352v21.076ZM31.035.257h-.516a3.72 3.72 0 0 1-3.555 3.523v.515c1.975.091 3.433 1.61 3.555 3.584h.516a3.73 3.73 0 0 1 3.556-3.584V3.81A3.776 3.776 0 0 1 31.035.257ZM32.19 8.821h-2.856v15.215h2.856V8.821ZM25.23 2.99h-2.886v21.045h2.887V2.99ZM104.119 8.487c-4.613 0-7.84 3.401-7.84 7.986 0 4.677 3.374 8.048 7.961 8.048 2.645 0 4.894-1.033 6.261-2.977l-2.006-1.7a5.264 5.264 0 0 1-4.255 2.035c-2.612 0-4.74-1.823-5.046-4.313h12.307a6.64 6.64 0 0 0 .091-1.275c.003-4.373-3.097-7.804-7.473-7.804Zm-4.922 6.62c.303-2.43 2.218-4.008 4.922-4.008 2.493 0 4.255 1.585 4.559 4.008h-9.48ZM116.823 12.829c0-1.153 1.245-1.853 2.977-1.853 1.701 0 2.795.85 3.343 1.702l2.278-1.428c-.941-1.336-2.643-2.763-5.53-2.763-3.433 0-5.956 1.67-5.956 4.493 0 5.65 8.939 3.372 8.939 6.804 0 1.366-1.337 2.185-3.221 2.185-1.975 0-3.316-1.184-4.037-1.974l-2.197 1.67c.546.791 2.306 2.856 6.229 2.856 4.011 0 6.108-2.065 6.108-4.798 0-5.953-8.933-3.706-8.933-6.894ZM130.77 12.83c0-1.153 1.246-1.854 2.979-1.854 1.701 0 2.795.85 3.342 1.702l2.279-1.423c-.941-1.336-2.644-2.764-5.53-2.764-3.435 0-5.956 1.67-5.956 4.494 0 5.65 8.939 3.371 8.939 6.803 0 1.366-1.338 2.186-3.223 2.186-1.975 0-3.316-1.184-4.037-1.974l-2.188 1.67c.548.791 2.307 2.856 6.23 2.856 4.012 0 6.108-2.065 6.108-4.798-.008-5.958-8.943-3.71-8.943-6.899ZM76.709 8.487c-3.92 0-8.053 2.368-8.053 8.594v12.663h2.857v-7.531c1.215 1.428 3.16 2.278 5.288 2.278 4.614 0 7.687-3.645 7.687-7.988 0-4.403-2.795-8.016-7.78-8.016Zm-.084 13.392c-2.705 0-5.166-1.914-5.166-5.406 0-3.219 2.461-5.374 5.166-5.374 2.884 0 5.014 2.064 5.014 5.374-.007 3.25-2.13 5.406-5.014 5.406ZM89.898 10.976V8.851h-2.856v15.215h2.856V16.26c0-3.796 2.307-5.011 5.349-4.8v-2.7c-2.797-.153-4.529 1.03-5.35 2.215ZM67.562 8.821h-3.495l-4.345 5.436-4.285-5.436H51.73l6.198 7.652-6.26 7.593h3.404l4.529-5.558 4.527 5.558h3.495l-6.26-7.683 6.2-7.562Z" fill="#fff"></path></svg>
        </div>
        <div class="flex ml-[160px]">
            <div class="bg-[#e81711] w-[58px] h-[52px] block rounded-[5px]">
                <i class="bi bi-book-fill text-[#ffffff] text-[20px] ml-[17px]"></i>
                <span class="text-[#fff]">Catalog</span>
            </div>
            <div>
                <input class="w-[687px] h-[52px] rounded-[5px] p-[10px]" type="search" placeholder="PlayStation 5">
                <a class="rounded-[100px] bg-[#ccff66]" style="padding: 10px 40px;" href="#">Find</a>
            </div>
            
        </div>


        <div class="flex ">
            <div class="bg-[#e81711] w-[58px] h-[52px] block ml-[5px] rounded-[5px]">
                <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" class="RedHeaderNavigationItem_RedHeaderNavigationItem__icon__lqhjb w-[24px] h-[24px] text-[#fff] ml-[17px] inline-block"><path d="M3.998 5.5 2 7.5v7h7V7.293L10.791 5.5H3.998Zm9.795-3H7l-2.002 2h6.793l2.002-2ZM10 7.707V14.5h6.793L19 12.287V5.5h-6.795L10 7.707ZM15.207 2.5l-2.002 2h6.801v6.787L22 9.293V2.5h-6.793ZM2 22.5h7v-7H2v7Zm18.006-3.006L22 17.5v-6.793l-1.994 1.994v6.793ZM10 15.5v7h7l2-2.006v-6.793L17.207 15.5H10Z" fill="currentColor"></path></svg>
                <span class="text-[#fff]">Orders</span>
            </div>

            <div class="bg-[#e81711] w-[58px] h-[52px] block ml-[5px] rounded-[5px]">
                <i class="bi bi-cart-fill text-[20px] text-[#fff] ml-[17px] inline-block "></i>
                <span class="text-[#fff]">Basket</span>
            </div>

            <div class="bg-[#e81711] w-[58px] h-[52px] block ml-[5px] rounded-[5px]">
                <i class="bi bi-emoji-smile text-[20px]  text-[#fff] ml-[17px] inline-block"></i>
                <span class="text-[#fff]">Login</span>
            </div>
        </div>
      </nav>

      <section>
        <div class="flex ml-[255px] mt-[10px]">
            <a class="bg-[#f0f4f7] rounded-[5px] mr-[5px]" style="padding: 8px 10px;" href="#">Hot products🔥</a>
            <a class="bg-[#f0f4f7] rounded-[5px]" style="padding: 8px 10px;" href="#">Top products</a>
        </div>

        <div class="flex ml-[255px] mt-[10px]">
            <a class="border-b-[1px] border-b-black mr-[5px]" style="padding: 8px 10px;" href="#">We recomended for you</a>
            <a class="" style="padding: 8px 10px;" href="#">Top products</a>
        </div>

        <div class="ml-[255px] mt-[10px] w-[1376px]">
            <div class="flex mb-[15px] mt-[15px]">
                <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            </div>
            
            <div class="flex mb-[15px] mt-[15px]">
                <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            </div>

            <div class="flex mb-[15px] mt-[15px]">
                <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            </div>

            <div class="flex mb-[15px] mt-[15px]">
                <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            <div class="block w-[220px] mr-[15px]">
                <img src="/src/assets/image.png" alt="">
                <div class="flex mb-[20px]">
                    <div class="block mr-[105px]">
                        <span class="text-[14px]">12,114.76 UZS</span>
                    </div>
                    <i class="bi bi-three-dots-vertical"></i>
                    
                </div>
                

                <span>HWetR Tulib Keychain</span>
            </div>
            </div>


            
        </div>
      </section>

      <div class="bg-[#e4e4e4] w-[100%] h-[300px] mt-[180px] ">

    <div>
      <div class="items-center flex ml-[220px] gap-[25px]">
        <div class="">
          <p>Покупателям</p>
          <p class="bg-white w-[96px] rounded-[5px] pl-[6px]  border mt-[10px]">Поддержка</p>
          <p class="bg-white w-[176px] rounded-[5px] pl-[6px] border mt-[10px] ">Календарь распродаж</p>
          <p class="bg-white w-[176px] rounded-[5px] pl-[6px] border mt-[10px] ">Справка AliExpress</p>
          <p class="">© AliExpress®</p>
          <p class="">2019 – 2026</p>
        </div>
        <div>
          <p>Партнёрам</p>
          <p class="bg-white w-[200px]  rounded-[5px] pl-[6px]  border mt-[10px]">Продавайте на AliExpress</p>
          <p class="bg-white w-[200px]  rounded-[5px] pl-[6px] border mt-[10px] ">Аффилиатная программа</p>
          <p class=" w-[300px]">На информационном ресурсе применяются <span class="text-blue-400">
              рекомендательные технологии</span></p>

        </div>

        <div>
          <p>О компании</p>
          <p class="bg-white  rounded-[5px] pl-[6px] w-[150px]  border mt-[10px]">Работа в AliExpress</p>
          <p class="bg-white  rounded-[5px] pl-[6px] w-[110px] border mt-[10px] ">Мы на Хабре</p>
          <p class=" w-[300px] text-blue-400">Политика конфиденциальности
            Пользовательские соглашения</p>

        </div>


        <div class=" bottom-[-930px]">
          <p>Мы в соцсетях</p>
          <p class="bg-white  rounded-[5px] pl-[6px] w-[150px]  border mt-[10px]">Вконтакте</p>
          <p class="bg-white  rounded-[5px] pl-[6px] w-[110px] border mt-[10px] ">Telegram</p>
          

        </div>
      </div>

    </div>
  </div>
</template>
