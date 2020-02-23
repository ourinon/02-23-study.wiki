 # 쇼핑몰 일부 만들기

- 회원 관리

- 상품 관리

- 주문 관리

클래스를 활용한 뷰 생성

    - 함수 vs 클래스 => 뷰의 재사용

    - 데코레이터 => 기능의 재사용

 DRF로 RESTfulAPI도 개발

cmd 에서

pip install virtualenv
- 가상환경 셋팅
- 가상 환경을 사용하는 이유는 프로젝트마다 따로 패키지를 만들어
- 관리 해야 하기때문이다. (라이브러리 충동 방지)

virtualenv fc_env
- 가상환경에서 파일 만들기

fc_env\Scripts\activate
- 경로 설정하기.

하지만
 .\activate.ps1 : 이 시스템에서 스크립트를 실행할 수 없으므로 C:\Users\20170218\Desktop\temp\naver_stock\venv\Scripts\ac

tivate.ps1 파일을 로드할 수 없습니다. 자세한 내용은 about_Execution_Policies(https://go.microsoft.com/fwlink/?LinkID=13

5170)를 참조하십시오.

위치 줄:1 문자:1

+ .\activate.ps1

+ ~~~~~~~~~~~~~~

    + CategoryInfo          : 보안 오류: (:) [], PSSecurityException

    + FullyQualifiedErrorId : UnauthorizedAccess
라는 경고가 뜨면서 Scripts에 오류가 생긴걸로 판단해서 해결방안을 찾았다.

Poweshell 관리자 모드로 들어간후,

Set-ExecutionPolicy Unrestricted 명령어를 실행한후 '모두 예'를 눌렀다.

문구를 보았을때 어떤 보안을 해제하는것으로 보인다.


그리고 쇼핑몰의 일부를 만들기때문에

프로젝트를 생성하고나서 회원관리, 상품, 주문 앱(기능)을 만든다.

This is a normal paragraph:

    django-admin startproject fc_django

    cd fc_django

    django-admin startapp fcuser
    django-admin startapp order
    django-admin startapp product

end code block

여기까지 프로젝트의 구상을 마친다.

## 각 모델 코딩

This is a normal paragraph:

    class Fcuser(models.Model):
        email = models.EmailField(verbose_name = '이메일')
        password = models.CharField(max_length=64,verbose_name = '비밀번호')
        register_date = models.DateTimeField(auto_now_add=True)

    class Meta:
        db_table = 'fc_fcuser'
        verbose_name = '사용자'
        verbose_name_plural = '사용자'

-----------------------------------------------

    class Order(models.Model):
        fcuser = models.ForeignKey('fcuser.Fcuser', on_delete=models.CASCADE, verbose_name = '사용자')
        product = models.ForeignKey('product.Product', on_delete=models.CASCADE, verbose_name = '상품')
        quantity = models.IntegerField(verbose_name = '수량')
        register_date = models.DateTimeField(auto_now_add=True)

    class Meta:
        db_table = 'fc_order'
        verbose_name = '사용자'
        Verbose_name_plural = '사용자' 

---------------------------------------------------

    class Product(models.Model):
        product = models.CharField(max_length=256, verbose_name = '상품')
        price = models.IntegerField(verbose_name = '가격')
        stuck = models.IntegerField(verbose_name = '재고')
        description = models.TextField(verbose_name = '상품 설명')
        register_date = models.DateTimeField(auto_now_add=True, verbose_name = '등록날짜')

    class Meta:
        db_table = 'fc_product'
        verbose_name = '상품'
        verbose_name_plural = '상품'

end code block

하고 난후 db에 저장하기 위해 마이그레이션을 이용한다.

### admin.py 로직

This is a normal paragraph:

    ERRORS:
    <class 'product.admin.ProductAdmin'>: (admin.E108) The value of 
    'list_display[0]' refers to 'name', which is not a callable, an
     attribute of 'ProductAdmin', or an attribute or method on 
    'product.Product'.

     list_display = ('변수',) 
이처럼 ,를 넣는 이유는 튜플로 인식시키기 위함이다.

    from .models import Fcuser

    class FcuserAdmin(admin.ModelAdmin):
        list_display = ('email',)

    admin.site.register(Fcuser, FcuserAdmin)

    from .models import Product

    class ProductAdmin(admin.ModelAdmin):
        list_display = ('name', 'price')

    admin.site.register(Product, ProductAdmin)

    from .models import Order

    class OrderAdmin(admin.ModelAdmin):
        list_display = ('fcuser', 'product')

    admin.site.register(Order, OrderAdmin)

end code block

![스크린샷(23)](https://user-images.githubusercontent.com/53414333/75113396-04437d80-5691-11ea-863d-3faf8ed28671.png)
