1. 士大夫撒地方
5. 送达发多少
2. 大师傅的说法
4. 是打发
3. 士大夫士大夫


***






```
public function index(){
        // 登录检测
        session('urlReferer',__SELF__);
        $this->isLogin();
        $mid = session('mid') ;

        $M_d = M('discount') ;
        $date_tmp = date('Y-m-d').' 12:00:00' ;
        $res_d_count = $M_d->where("getdate='".$date_tmp."'")->count();
        $res_d_decrease = $M_d->where("getdate='".$date_tmp."'")->sum('decrease');
        if($res_d_decrease<100){
            $res_d_decrease_begin = 0 ;
        }else{
            $res_d_decrease_begin = $res_d_decrease - 100 ;
        }

        $this->assign('res_d_count',$res_d_count);
        $this->assign('res_d_decrease',$res_d_decrease);
        $this->assign('res_d_decrease_begin',$res_d_decrease_begin);
        $this->display();
    }

```
__来吧__


> > 大是打发第三方第三方    

