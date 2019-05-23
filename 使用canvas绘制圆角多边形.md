
        var canvas = document.getElementById("canvas");
        var ctx = canvas.getContext("2d");
        ctx.beginPath();

        const N = 5, R = 100, a=-90; // N变形，边长为R，起始点偏移角度a
        const r = 10; // 夹角圆弧半径
        const x=200,y=200; // 图形中心点坐标，建议为canvas中心点


        var b = 90 - 180/N ;  // 1/2夹角角度
        var pA = [], f_pA=[]; // 基准点坐标组，辅助线坐标组
        
        // 页面基准点参数
        var new_x = (R-Math.cos(Math.PI/180*(b))*r);
        var new_y = Math.sin(Math.PI/180*(b))*r;
        var new_R = Math.sqrt(new_x*new_x,new_y*new_y);
        var new_a = a - Math.atan(new_y/new_x) / (Math.PI/180);
   
        // 通用方法 - 绘制直线夹角
        var drawLine = function(index,point){
            if (index) {
                ctx.lineTo(point.x, point.y);
            } else {
                ctx.moveTo(point.x, point.y);
            }
        }

        // 通用方法 - 绘制圆角夹角
        var drawRadius = function(){
            for(let i =0;i <= N; i++){
                if(i == 0){
                    ctx.moveTo(pA[i].x, pA[i].y);
                    ctx.arcTo(f_pA[i].x,f_pA[i].y,f_pA[i+1].x,f_pA[i+1].y,r);
                } else if (i == N) {
                    ctx.lineTo(pA[i].x, pA[i].y);
                } else {
                    ctx.lineTo(pA[i].x, pA[i].y);
                    ctx.arcTo(f_pA[i].x,f_pA[i].y,f_pA[i+1].x,f_pA[i+1].y,r);
                }
            }
        }

        // 采集基准点、辅助线起止点坐标
        for(let i = 0 ;i <= N; i++){
            var point = {},f_point={};
            point.x = x+ Math.cos(Math.PI/180* (new_a+360/N *i)) * new_R;
            point.y = y+ Math.sin(Math.PI/180* (new_a+360/N *i)) * new_R; 
            pA.push(point);

            f_point.x = x+ Math.cos(Math.PI/180* (a+360/N *i)) * R;
            f_point.y = y+ Math.sin(Math.PI/180* (a+360/N *i)) * R; 
            f_pA.push(f_point);
        }
        drawRadius();
        ctx.fill();
