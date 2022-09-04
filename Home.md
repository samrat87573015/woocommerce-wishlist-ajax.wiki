html code




<div class="header-wishlist-icon">
   <a href="<?php echo get_page_link(2402); ?>"><i class="fa-light fa-heart"></i></a>
   <span class="wishlist-count">
      <?php 
         $count = 0;
         if( function_exists( 'yith_wcwl_count_products' ) ){
            echo $count = yith_wcwl_count_products();
         }
      ?>
   </span>
</div>