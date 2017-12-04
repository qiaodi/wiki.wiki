Android视差(Parallax)效果总结
前言

最近项目改版，需要列表中的某些图片会跟随列表做Parallax效果。由于之前没涉及过类似的开发，因此摸索模式由此开始。
注:效果图视频因为淘宝关闭非商家上传视频，导致无法上传
parallax.gif

目标

通用：对所有可滚动的View，包含 ListView,RecyclerView,ScrollView等都必须通用
高移植性： 一处撸代码，随时可用，开发者不用关心ImageView到底被怎么布局到页面
解耦：完全与列表自身的滚动解耦，对ImageView来说最好不要通过列表实例来获取滚动监听
流畅度：加入 Parallax 效果后不能影响页面滚动的流畅度，也就是不能引起卡顿
方案

1、监听View滚动

刚开始会想办法将可滚动的View实例传递给ImageView或者让ImageView能监听可滚动的View的滚动，但是由于可滚动的View的未知性，所以不能让开发者每次都去关心到底是何种可滚动的View,因此只能另辟蹊径找到了ImageView其实自身位置发生变化的时候，是完全可以监听到，而不必要关心父布局怎么滚动。

  view.getViewTreeObserver().addOnScrollChangedListener(this);
这样就能完美通用的监听到了View自身的滚动。

2、定位View滚动区域(Y轴变化区域)

Paste Image.png

如图示例，整个ImageView的滚动区域范围是在 TopY和BottomY之间的，这个区域范围一般是需要根据实际的情况来决定。示例中内容区域实际是一个ViewPager,因此我采用了如下方式来获取 TopY和BottomY的值范围

 if(mRootViewHeight == 0){
            final View root = 
            getRootView().findViewWithTag(R.id.root_view_pager);//通过tag来找到对应的Content区域
            root.post(new Runnable() {
                @Override
                public void run() {
                    mRootViewHeight = root.getHeight();
                    root.getLocationInWindow(mRootLocation);
                }
            });
        }


  /**
     * Get bottom y location where {@link ParallaxImageView}'s top line become become invisible
     * (top move outside of the content parent view.)
     * @return float value
     */
    protected float getBottomY(){
        return mRootViewHeight + mRootLocation[1];
    }

    /**
     * Get top y location where {@link ParallaxImageView}'s bottom line become invisible
     * (bottom move outside of the content parent view.)
     * @return float value
     */
    protected float getTopY(int vHeight){
        return vHeight - mRootLocation[1];
    }       
3、图片剪裁后真实的宽高

因为在使用 Parallax效果时 ImageView必须设置为 CENTER_CROP, 这样就在图片过大时将四周都剪裁，才能有多余的空间实现 Parallax。一个图片在实际被渲染CROP到ImageView后宽高都是会发生变化的，而这些都跟手机屏幕的宽高比有很大关系，可见ImageView源码：


if (ScaleType.CENTER_CROP == mScaleType) {
                mDrawMatrix = mMatrix;

                float scale;
                float dx = 0, dy = 0;

                if (dwidth * vheight > vwidth * dheight) {
                    scale = (float) vheight / (float) dheight; 
                    dx = (vwidth - dwidth * scale) * 0.5f;
                } else {
                    scale = (float) vwidth / (float) dwidth;
                    dy = (vheight - dheight * scale) * 0.5f;
                }

                mDrawMatrix.setScale(scale, scale);
                mDrawMatrix.postTranslate((int) (dx + 0.5f), (int) (dy + 0.5f));
            } 

因此需要获取到真实手机中图片的宽高。很庆幸的是ImageView有获取图片剪裁效果的矩阵数据


        protected float[] mValues = new float[9];
        getImageMatrix().getValues(mValues);

每个矩阵对应的值恰巧就是ImageView对应的变化数据


    public static final int MSCALE_X = 0;   //!< use with getValues/setValues
    public static final int MSKEW_X  = 1;   //!< use with getValues/setValues
    public static final int MTRANS_X = 2;   //!< use with getValues/setValues
    public static final int MSKEW_Y  = 3;   //!< use with getValues/setValues
    public static final int MSCALE_Y = 4;   //!< use with getValues/setValues
    public static final int MTRANS_Y = 5;   //!< use with getValues/setValues
    public static final int MPERSP_0 = 6;   //!< use with getValues/setValues
    public static final int MPERSP_1 = 7;   //!< use with getValues/setValues
    public static final int MPERSP_2 = 8;   //!< use with getValues/setValues 

所以图片真实的宽高我们可以根据下述方法来得到：


            int iWidth = (int) (imageView.getDrawable().getIntrinsicWidth() * mValues[Matrix.MSCALE_X]+ 0.5f);
            int iHeight = (int) (imageView.getDrawable().getIntrinsicHeight() * mValues[Matrix.MSCALE_Y] + 0.5f);

4、图片偏移算法


 -------------------  -getTopY(vHeight) -> -maxY
 -  the top area
 -
 ------------------- top line
 -
 -
 -
 -  the content area  y -> ???
 -
 -
 -
 -
 ------------------- getBottomY -> maxY (bottom line)
 -   the bottom area
 -
 ------------------- 

topY: 表示ImageView我们所关心的最上方的坐标(相对屏幕)
bottomY: 表示ImageView我们所关心的最下方的坐标（相对屏幕）
vHeight: ImageView控件实际高度
iHeight: 图片剪裁后的高度
maxY: 图片剪裁后最大的偏移量 = (Math.abs(iHeight - vHeight) / 2)
y: ImageView在屏幕中左上角的Y坐标 getLocationInWindow(mImageLocation)

从上述描述既能得到一个等式:

(getBottomY() + getTopY(vHeight)) / 2 * maxY = (getBottomY() - y) / (maxY - transY)

推出 => transY = (2 * maxY * y + maxY * (getTopY(vHeight) - getBottomY())) / (getTopY(vHeight) + getBottomY());

5、响应列表滚动

之前设置了ImageView滚动的监听，


 getViewTreeObserver().addOnScrollChangedListener(this);

在每次发生滚动时触发强制重新刷新


  @Override
    public void onScrollChanged() {
        invalidate();
    }

在onDraw里面根据上述算法移动canvas

    canvas.translate(0,translateY);
6、性能方面

只是在位置滚动的时候触发了onDraw，相比直接 translationY之类的操作会好很多，因为不可能触发父View的绘制，只是操作canvas而已。


public void setTranslationY(float translationY) {
        if (translationY != getTranslationY()) {
            invalidateViewProperty(true, false);
            mRenderNode.setTranslationY(translationY);
            invalidateViewProperty(false, true);

            invalidateParentIfNeededAndWasQuickRejected();
        }
    }

总结

此方式在此只是实例了上下滚动的情况，也同样适用于左右滑动~ 实际的效果跟 图片/控件 的宽高比有很大关系~~