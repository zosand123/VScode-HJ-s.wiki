Welcome to the VScode-HJ-s wiki!
```
$("select[name='food1']").mouseleave(function(){ //mouseleave로 하자 마우스가 스칠때마다 창이생기는 문제 발생 > 해결책을 더 찾아봐야함
    if($('select[name="food1"]>option:selected').val()=='korean'){ 
        select=$('<select>').attr('name','korean').addClass('korean')
        option1=$('<option>--선택--</option>').attr('value','choice')
        option2=$('<option>불고기</option>').attr('value','불고기')
        option3=$('<option>비빔밥</option>').attr('value','비빔밥')
        option4=$('<option>해물찜</option>').attr('value','해물찜')
        kind1=select.append(option1).append(option2).append(option3).append(option4)
        $('.kind').append(kind1)
        $(document).on('mouseleave','.korean',function(){ 
            if($('.korean>option:selected').val()!='choice'){ //--선택--으로 냅뒀을때도 알림창이 떠서 if문 추가
                alert('좋아하는 음식은 '+$('.korean>option:selected').val())
                return; //return을 안하면 계속 창이뜸
            }
        })
    }
  
})
```