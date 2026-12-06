<!DOCTYPE html>
<html lang="ar" dir="rtl"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="robots" content="noindex,nofollow">
<title>لوحة تحكم ABDO AX</title>
<style>
:root{--bg:#0d0c0b;--cd:#171513;--tx:#f1ece3;--mu:#9a9285;--gd:#c9a96e;--bd:#2a2622;--ok:#4cc27f;--no:#ff7b6b;color-scheme:dark}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font-family:Cairo,Tahoma,Arial,sans-serif;line-height:1.7}
header{position:sticky;top:0;z-index:5;background:var(--bg);border-bottom:1px solid var(--bd);display:flex;justify-content:space-between;align-items:center;padding:10px 14px}
header b{color:var(--gd);letter-spacing:2px}
nav{display:flex;gap:6px;overflow-x:auto;padding:10px 14px;border-bottom:1px solid var(--bd);position:sticky;top:51px;background:var(--bg);z-index:4}
nav button{white-space:nowrap}
main{max-width:900px;margin:0 auto;padding:14px 14px 80px}
.w{max-width:420px;margin:60px auto;padding:0 16px}
h1,h2,h3{margin:8px 0}h2{font-size:19px}h1{color:var(--gd)}
button{font:inherit;cursor:pointer;border:0;border-radius:999px;padding:9px 18px;background:var(--gd);color:#14110f;font-weight:700}
button.g{background:transparent;color:var(--tx);border:1px solid var(--bd)}
button.r{background:#c0392b;color:#fff}
button.on{background:var(--gd);color:#14110f}
nav button:not(.on){background:transparent;color:var(--tx);border:1px solid var(--bd)}
input,select,textarea{font:inherit;width:100%;padding:10px;margin:4px 0 10px;border-radius:6px;border:1px solid #3a342d;background:var(--bg);color:var(--tx)}
input[type=checkbox]{width:auto;margin:0 0 0 8px}
label{font-size:14px;color:var(--mu);display:block}
.box{background:var(--cd);border:1px solid var(--bd);border-radius:10px;padding:12px;margin:10px 0}
.row{display:flex;gap:10px;align-items:center;justify-content:space-between;flex-wrap:wrap}
.g2{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.cards{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}
@media(min-width:700px){.cards{grid-template-columns:repeat(4,1fr)}}
.card{background:var(--cd);border:1px solid var(--bd);border-radius:10px;padding:12px}
.card b{display:block;font-size:20px;color:var(--gd)}
.it{display:flex;gap:10px;align-items:center;background:var(--cd);border:1px solid var(--bd);border-radius:10px;padding:10px;margin:8px 0;cursor:pointer}
.it .im{width:56px;height:56px;border-radius:8px;background:var(--bd);display:flex;align-items:center;justify-content:center;font-size:26px;overflow:hidden;flex:none}
.it img{width:100%;height:100%;object-fit:cover}
.mu{color:var(--mu);font-size:13px}.ok{color:var(--ok)}.no{color:var(--no)}
.tag{font-size:12px;padding:2px 10px;border-radius:999px;border:1px solid var(--bd);white-space:nowrap}
.chips{display:flex;flex-wrap:wrap;gap:6px;margin:4px 0 10px}
.chip{padding:5px 12px;background:transparent;color:var(--tx);border:1px solid var(--bd)}
.chip.on{background:var(--gd);color:#14110f}
#modal{position:fixed;inset:0;background:#000a;z-index:20;display:none;align-items:flex-end;justify-content:center}
#modal.s{display:flex}
#mb{background:var(--bg);width:100%;max-width:640px;max-height:92vh;overflow:auto;border-radius:16px 16px 0 0;padding:16px 16px 28px}
#toast{position:fixed;bottom:18px;left:50%;transform:translateX(-50%);background:#3a1d18;color:#fff;padding:10px 18px;border-radius:999px;opacity:0;pointer-events:none;transition:.25s;z-index:30;max-width:92%;text-align:center}
#toast.show{opacity:1}#toast.ok{background:#173d27}
table{width:100%;border-collapse:collapse;font-size:14px}
td,th{border-bottom:1px solid var(--bd);padding:6px 4px;text-align:start}
.thumb{display:inline-block;position:relative;margin:4px}
.thumb img{width:76px;height:76px;object-fit:cover;border-radius:8px}
.thumb button{position:absolute;top:-6px;inset-inline-start:-6px;padding:0;width:24px;height:24px;border-radius:50%;background:#c0392b;color:#fff}
</style></head><body>

<div id="login" class="w" hidden>
  <h1>ABDO AX</h1>
  <div class="mu">لوحة الإدارة. الدخول للمصرح لهم فقط.</div>
  <div class="box">
    <label>الإيميل</label><input id="em" type="email" dir="ltr" autocomplete="username">
    <label>الباسورد</label><input id="pw" type="password" dir="ltr" autocomplete="current-password">
    <button data-a="login" style="width:100%">دخول</button>
    <div id="lerr" class="no" style="margin-top:8px"></div>
  </div>
</div>

<div id="app" hidden>
  <header><b>ABDO AX · الإدارة</b><button class="g" data-a="out">خروج</button></header>
  <nav id="nav"></nav>
  <main id="main"></main>
</div>
<div id="modal"><div id="mb"></div></div>
<div id="toast"></div>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/dist/umd/supabase.js"></script>
<script>
const URL_='https://vlcalcckxdsighsfolko.supabase.co';
const KEY='sb_publishable_MdT2A4ketMlHOcp_M1Tv1Q_r037tz4G';
const db=supabase.createClient(URL_,KEY);
const $=s=>document.querySelector(s);
const esc=s=>String(s==null?'':s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const r2=n=>Math.round(n*100)/100;
const money=n=>r2(Number(n||0)).toLocaleString('ar-EG')+' ج';
const ST={new:'جديد',review:'قيد المراجعة',confirmed:'تم التأكيد',sent_to_supplier:'تم إرساله للمورد',processing:'قيد التجهيز',shipping:'قيد الشحن',delivered:'تم التسليم',cancelled:'ملغي',returned:'مرتجع'};
const PS={pending:'لم يُدفع',paid:'مدفوع',failed:'فشل الدفع',refunded:'مسترد'};
const CURS=['EGP','USD','CNY','EUR','SAR','AED','KWD','QAR','BHD','OMR'];
const TABS=[['dash','📊 الرئيسية'],['prods','📦 المنتجات'],['ords','🧾 الطلبات'],['sett','⚙️ الإعدادات']];
let me=null,tab='dash',rates={EGP:1},products=[],orders=[],cur={},curO=null,filt='all',oq='',pq='',S={},dc='';

function fmtErr(e){const m=(e&&e.message)||String(e);if(e&&e.code==='23505')return 'قيمة مكررة (مثلاً كود SKU مستخدم قبل كده)';if(e&&(e.code==='42501'||/row-level security|permission/i.test(m)))return 'غير مسموح لك بالعملية دي (صلاحية)';return m}
function toast(t,ok){const e=$('#toast');e.textContent=t;e.className=ok?'ok show':'show';clearTimeout(toast.t);toast.t=setTimeout(()=>e.className='',3600)}
const main=h=>{$('#main').innerHTML=h};
const loading='<div class="mu">جاري التحميل...</div>';
const errH=e=>`<div class="box no">تعذر التحميل: ${esc(fmtErr(e))}</div>`;
const openM=h=>{$('#mb').innerHTML=h;$('#modal').classList.add('s')};
const closeM=()=>$('#modal').classList.remove('s');
const num=id=>{const v=($('#'+id).value||'').trim();return v===''?null:Number(v)};
const val=id=>($('#'+id).value||'').trim();
const list=s=>String(s||'').split(/[,،]/).map(x=>x.trim()).filter(Boolean);

/* ===== الدخول ===== */
function showLogin(msg){$('#app').hidden=true;$('#login').hidden=false;$('#lerr').textContent=msg||''}
async function enter(user){
  const p=await db.from('profiles').select('role').eq('id',user.id).single();
  if(p.error||!p.data||!['admin','staff'].includes(p.data.role)){await db.auth.signOut();showLogin('الحساب ده مفيش عنده صلاحية إدارة');return}
  me={id:user.id,email:user.email,role:p.data.role};
  const c=await db.from('currencies').select('code,egp_per_unit');
  rates={EGP:1};(c.data||[]).forEach(x=>{if(x.egp_per_unit)rates[x.code]=Number(x.egp_per_unit)});
  $('#login').hidden=true;$('#app').hidden=false;go('dash');
}
function go(t){tab=t;$('#nav').innerHTML=TABS.map(x=>`<button class="${x[0]===t?'on':''}" data-a="go" data-v="${x[0]}">${x[1]}</button>`).join('');scrollTo(0,0);({dash,prods,ords,sett})[t]()}

/* ===== لوحة الإحصائيات ===== */
async function dash(){
  main(loading);const r=await db.rpc('dashboard_stats');if(r.error)return main(errH(r.error));
  const d=r.data,bs=d.by_status||{},tot=Object.values(bs).reduce((a,b)=>a+Number(b),0);
  const act=['new','review','confirmed','sent_to_supplier','processing','shipping'].reduce((a,k)=>a+Number(bs[k]||0),0);
  main(`<h2>نظرة عامة</h2><div class="cards">
  <div class="card">إجمالي الطلبات<b>${tot}</b></div><div class="card">طلبات جديدة<b>${bs.new||0}</b></div>
  <div class="card">قيد التنفيذ<b>${act}</b></div><div class="card">تم التسليم<b>${bs.delivered||0}</b></div>
  <div class="card">ملغية<b>${bs.cancelled||0}</b></div><div class="card">المبيعات<b>${money(d.sales_egp)}</b></div>
  <div class="card">الربح الفعلي<b>${money(d.profit_actual_egp)}</b><span class="mu">طلبات تم تسليمها وتكلفتها مسجلة</span></div>
  <div class="card">الربح المتوقع<b>${money(d.profit_expected_egp)}</b><span class="mu">حسب التكلفة المسجلة بالمنتجات</span></div></div>
  <div class="box"><h3>الأكثر مبيعاً</h3>${(d.best_sellers||[]).map(x=>`<div class="row"><span>${esc(x.name)}</span><b>${x.qty}</b></div>`).join('')||'<span class="mu">مفيش مبيعات لسه</span>'}</div>
  <div class="box"><h3>مخزون منخفض (5 أو أقل)</h3>${(d.low_stock||[]).map(x=>`<div class="row"><span>${esc(x.name)}</span><b class="no">${x.qty}</b></div>`).join('')||'<span class="mu">لا يوجد</span>'}</div>`);
}

/* ===== المنتجات ===== */
async function prods(){
  main(loading);const r=await db.from('products').select('*').order('created_at',{ascending:false});
  if(r.error)return main(errH(r.error));products=r.data;
  main(`<div class="row"><h2>المنتجات (${products.length})</h2><button data-a="padd">＋ منتج جديد</button></div><input id="ps" placeholder="🔍 ابحث بالاسم أو القسم أو الكود" value="${esc(pq)}"><div id="plist"></div>`);drawP();
}
function drawP(){
  const q=pq.trim().toLowerCase(),a=products.filter(p=>!q||[p.name,p.category,p.sku].join(' ').toLowerCase().includes(q));
  $('#plist').innerHTML=a.map(p=>`<div class="it" data-a="pedit" data-v="${p.id}"><div class="im">${p.images&&p.images[0]?`<img src="${esc(p.images[0])}" alt="">`:'📦'}</div><div style="flex:1"><b>${esc(p.name)}</b><div class="mu">${esc(p.category||'بدون قسم')}${p.sku?' · '+esc(p.sku):''}</div><div>${money(p.price_egp)}${p.old_price_egp>p.price_egp?` <s class="mu">${money(p.old_price_egp)}</s>`:''}</div></div><div>${!p.is_active?'<span class="tag">مخفي</span>':(!p.in_stock||(p.track_stock&&p.stock_qty<=0))?'<span class="tag no">نفذ</span>':p.track_stock?`<span class="tag">${p.stock_qty} قطعة</span>`:'<span class="tag ok">متوفر</span>'}</div></div>`).join('')||'<div class="mu">مفيش منتجات. اضغط "منتج جديد" وابدأ.</div>';
}
function blankP(){return {id:null,name:'',category:'',sku:'',description:'',price_egp:'',old_price_egp:'',cost:'',cost_currency:'EGP',colors:[],images:[],track_stock:false,stock_qty:0,in_stock:true,is_best_seller:false,is_active:true,lead_time_days:''}}
function openP(id){
  cur=id?JSON.parse(JSON.stringify(products.find(x=>x.id===id))):blankP();cur.images=cur.images||[];
  const p=cur,cats=[...new Set(products.map(x=>x.category).filter(Boolean))];
  openM(`<h2>${p.id?'تعديل منتج':'منتج جديد'}</h2>
  <label>اسم المنتج *</label><input id="f_name" value="${esc(p.name)}">
  <label>القسم</label><input id="f_cat" list="cats" value="${esc(p.category||'')}"><datalist id="cats">${cats.map(c=>`<option value="${esc(c)}">`).join('')}</datalist>
  <label>كود المنتج (SKU)</label><input id="f_sku" dir="ltr" value="${esc(p.sku||'')}">
  <label>الوصف</label><textarea id="f_desc" rows="3">${esc(p.description||'')}</textarea>
  <div class="g2"><div><label>سعر البيع (جنيه) *</label><input id="f_price" type="number" step="any" inputmode="decimal" data-live value="${p.price_egp??''}"></div>
  <div><label>السعر قبل الخصم</label><input id="f_old" type="number" step="any" inputmode="decimal" value="${p.old_price_egp??''}"></div></div>
  <div class="box"><b>💰 التكلفة والتحويل للجنيه</b>
  <label>تكلفة الشراء من المورد</label><input id="f_cost" type="number" step="any" inputmode="decimal" data-live value="${p.cost??''}">
  <label>عملة التكلفة</label><div class="chips">${CURS.map(c=>`<button type="button" class="chip ${c===(p.cost_currency||'EGP')?'on':''}" data-a="pcc" data-v="${c}">${c}</button>`).join('')}</div>
  <div id="pinfo" class="mu"></div>
  <label>هامش الربح المطلوب %</label><input id="f_mg" type="number" step="any" inputmode="decimal">
  <button type="button" class="g" data-a="pcalc">احسب سعر البيع من التكلفة</button></div>
  <label>الألوان (افصل بفاصلة)</label><input id="f_colors" value="${esc((p.colors||[]).join('، '))}">
  <div class="box"><label><input type="checkbox" id="f_track" ${p.track_stock?'checked':''}> تتبع المخزون بالكمية</label>
  <label>الكمية في المخزون</label><input id="f_qty" type="number" inputmode="numeric" value="${p.stock_qty||0}">
  <label><input type="checkbox" id="f_in" ${p.in_stock?'checked':''}> متوفر للبيع</label></div>
  <label>مدة التجهيز (أيام)</label><input id="f_lead" type="number" inputmode="numeric" value="${p.lead_time_days??''}">
  <label><input type="checkbox" id="f_best" ${p.is_best_seller?'checked':''}> ⭐ من الأكثر مبيعاً</label>
  <label><input type="checkbox" id="f_act" ${p.is_active?'checked':''}> ظاهر في المتجر</label>
  <b>الصور</b><div id="imgs"></div><input type="file" id="f_files" accept="image/*" multiple>
  <div class="row" style="margin-top:12px"><button data-a="psave">💾 حفظ</button><button class="g" data-a="close">إغلاق</button>${p.id?'<button class="r" data-a="pdel">حذف</button>':''}</div>`);
  drawImgs();pinfo();
}
function drawImgs(){$('#imgs').innerHTML=cur.images.map((u,i)=>`<span class="thumb"><img src="${esc(u)}" alt=""><button type="button" data-a="pimg" data-v="${i}">×</button></span>`).join('')||'<div class="mu">مفيش صور لسه</div>'}
function pinfo(){
  const e=$('#pinfo');if(!e)return;const c=parseFloat($('#f_cost').value),k=cur.cost_currency||'EGP',r=rates[k],p=parseFloat($('#f_price').value);
  if(!c){e.textContent='اكتب تكلفة الشراء عشان تتحوّل للجنيه';return}
  if(!r){e.textContent='⚠️ حدد سعر صرف '+k+' من الإعدادات';return}
  const eg=r2(c*r);e.innerHTML=`التكلفة بالجنيه: <b>${eg} ج</b>`+(k!=='EGP'?` (1 ${k} = ${r} ج)`:'')+(!isNaN(p)?` · الربح المتوقع: <b class="${p-eg>=0?'ok':'no'}">${r2(p-eg)} ج</b>`:'');
}
function shrink(file){return new Promise((res,rej)=>{const im=new Image(),u=URL.createObjectURL(file);im.onload=()=>{const m=1200,s=Math.min(1,m/Math.max(im.width,im.height)),c=document.createElement('canvas');c.width=Math.round(im.width*s);c.height=Math.round(im.height*s);c.getContext('2d').drawImage(im,0,0,c.width,c.height);c.toBlob(b=>{URL.revokeObjectURL(u);b?res(b):rej(new Error('تعذر معالجة الصورة'))},'image/jpeg',.85)};im.onerror=()=>rej(new Error('ملف الصورة غير صالح'));im.src=u})}
async function upImgs(files){
  toast('جاري رفع الصور...',1);
  for(const f of files){try{const b=await shrink(f),path=Date.now()+'-'+Math.random().toString(36).slice(2,8)+'.jpg',r=await db.storage.from('product-images').upload(path,b,{contentType:'image/jpeg'});if(r.error)throw r.error;cur.images.push(db.storage.from('product-images').getPublicUrl(path).data.publicUrl)}catch(e){toast('فشل رفع صورة: '+fmtErr(e))}}
  drawImgs();
}
async function psave(){
  const name=val('f_name'),price=num('f_price');
  if(!name)return toast('اكتب اسم المنتج');if(price==null||price<0||isNaN(price))return toast('اكتب سعر البيع');
  const row={name,sku:val('f_sku')||null,category:val('f_cat')||null,description:val('f_desc'),price_egp:price,old_price_egp:num('f_old'),cost:num('f_cost'),cost_currency:cur.cost_currency||'EGP',colors:list(val('f_colors')),images:cur.images,track_stock:$('#f_track').checked,stock_qty:Math.max(0,parseInt(val('f_qty'))||0),in_stock:$('#f_in').checked,is_best_seller:$('#f_best').checked,is_active:$('#f_act').checked,lead_time_days:num('f_lead')};
  const r=cur.id?await db.from('products').update(row).eq('id',cur.id):await db.from('products').insert(row);
  if(r.error)return toast(fmtErr(r.error));closeM();toast('تم الحفظ ✅',1);prods();
}

/* ===== الطلبات ===== */
async function ords(){
  main(loading);const r=await db.from('orders').select('*, order_items(*), shipments(*)').order('created_at',{ascending:false}).limit(300);
  if(r.error)return main(errH(r.error));orders=r.data;drawO();
}
function drawO(){
  const cnt=k=>k==='all'?orders.length:orders.filter(o=>o.status===k).length;
  main(`<h2>الطلبات</h2><input id="os" placeholder="🔍 رقم الطلب أو اسم العميل أو الهاتف" value="${esc(oq)}">
  <div class="chips">${['all',...Object.keys(ST)].map(k=>`<button class="chip ${filt===k?'on':''}" data-a="ofl" data-v="${k}">${k==='all'?'الكل':ST[k]} (${cnt(k)})</button>`).join('')}</div><div id="olist"></div>`);listO();
}
function listO(){
  const q=oq.trim().toLowerCase(),a=orders.filter(o=>(filt==='all'||o.status===filt)&&(!q||[o.order_no,o.customer_name,o.phone_intl].join(' ').toLowerCase().includes(q)));
  $('#olist').innerHTML=a.map(o=>`<div class="it" data-a="oopen" data-v="${o.id}"><div style="flex:1"><b>${esc(o.order_no)}</b> · ${esc(o.customer_name)}<div class="mu">${new Date(o.created_at).toLocaleString('ar-EG')} · ${esc(o.region||'')}</div><div>${money(o.total_egp)} · ${PS[o.payment_status]}</div></div><span class="tag">${ST[o.status]}</span></div>`).join('')||'<div class="mu">مفيش طلبات مطابقة</div>';
}
async function openO(id){
  curO=orders.find(x=>x.id===id);const o=curO,sh=(o.shipments||[])[0]||{};
  const opt=(m,v)=>Object.keys(m).map(k=>`<option value="${k}" ${k===v?'selected':''}>${m[k]}</option>`).join('');
  const msg=`أهلاً ${o.customer_name}، بخصوص طلبك رقم ${o.order_no} من ABDO AX. حالة الطلب: ${ST[o.status]}.`;
  openM(`<h2>${esc(o.order_no)}</h2><div class="mu">${new Date(o.created_at).toLocaleString('ar-EG')}</div>
  <div class="box"><b>${esc(o.customer_name)}</b><br><a href="tel:${esc(o.phone_intl)}" style="color:var(--gd)" dir="ltr">${esc(o.phone_intl)}</a><br>
  📍 ${esc([o.region,o.city,o.street,o.address_details].filter(Boolean).join(' - '))}${o.notes?`<br>📝 ${esc(o.notes)}`:''}</div>
  <div class="box"><table><tr><th>المنتج</th><th>كمية</th><th>سعر</th><th>تكلفة</th></tr>${(o.order_items||[]).map(i=>`<tr><td>${esc(i.product_name)}${i.color?`<div class="mu">${esc(i.color)}</div>`:''}</td><td>${i.qty}</td><td>${money(i.unit_price_egp*i.qty)}</td><td>${i.unit_cost_egp==null?'-':money(i.unit_cost_egp*i.qty)}</td></tr>`).join('')}</table>
  <div class="row"><span>المنتجات</span><b>${money(o.subtotal*o.fx_to_egp)}</b></div><div class="row"><span>الشحن</span><b>${money(o.shipping_cost*o.fx_to_egp)}</b></div><div class="row"><span>الإجمالي</span><b class="ok">${money(o.total_egp)}</b></div>
  <div class="mu">الدفع: ${o.payment_method==='cod'?'عند الاستلام':o.payment_method==='vodafone_cash'?'فودافون كاش':esc(o.payment_method)}</div><div id="oprofit" class="mu"></div></div>
  <div class="g2"><div><label>حالة الطلب</label><select id="o_st">${opt(ST,o.status)}</select></div><div><label>حالة الدفع</label><select id="o_ps">${opt(PS,o.payment_status)}</select></div></div>
  <label>طريقة الشحن</label><select id="o_sm"><option value="">غير محددة</option><option value="supplier" ${o.shipping_method==='supplier'?'selected':''}>المورد يشحن مباشرة</option><option value="store" ${o.shipping_method==='store'?'selected':''}>المتجر يدير الشحن</option></select>
  <div class="g2"><div><label>شركة الشحن</label><input id="o_car" value="${esc(sh.carrier||'')}"></div><div><label>رقم التتبع</label><input id="o_tr" dir="ltr" value="${esc(sh.tracking_no||'')}"></div></div>
  <div class="box"><b>التكاليف الفعلية (بالجنيه)</b><div class="g2">
  <div><label>تكلفة المنتجات الفعلية</label><input id="o_ac" type="number" step="any" value="${o.actual_cost_egp??''}"></div>
  <div><label>تكلفة الشحن الفعلية</label><input id="o_as" type="number" step="any" value="${o.actual_shipping_cost_egp??''}"></div>
  <div><label>رسوم الدفع</label><input id="o_pf" type="number" step="any" value="${o.payment_fees_egp||0}"></div>
  <div><label>مصاريف أخرى</label><input id="o_oe" type="number" step="any" value="${o.other_expenses_egp||0}"></div>
  <div><label>تكلفة المرتجع</label><input id="o_rc" type="number" step="any" value="${o.return_cost_egp||0}"></div></div></div>
  <div class="box"><b>سجل الحالات</b><div id="ohist" class="mu">جاري التحميل...</div></div>
  <div class="row"><button data-a="osave">💾 حفظ</button><a href="https://wa.me/${esc(o.phone_intl.replace('+',''))}?text=${encodeURIComponent(msg)}" target="_blank" rel="noopener"><button type="button" class="g">💬 مراسلة العميل</button></a><button class="g" data-a="close">إغلاق</button></div>`);
  const [h,p]=await Promise.all([db.from('order_status_history').select('*').eq('order_id',id).order('changed_at'),db.from('order_profit').select('net_profit_egp,is_actual,cost_complete').eq('id',id).single()]);
  if($('#ohist'))$('#ohist').innerHTML=(h.data||[]).map(x=>`<div>${new Date(x.changed_at).toLocaleString('ar-EG')} · ${x.from_status?ST[x.from_status]+' ← ':''}<b>${ST[x.to_status]}</b></div>`).join('')||'لا يوجد';
  if(p.data&&$('#oprofit'))$('#oprofit').innerHTML=`${p.data.is_actual?'الربح الفعلي':'الربح المتوقع'}: <b class="${p.data.net_profit_egp>=0?'ok':'no'}">${money(p.data.net_profit_egp)}</b>${p.data.cost_complete?'':' (تكلفة بعض المنتجات غير مسجلة)'}`;
}
async function osave(){
  const o=curO,upd={status:val('o_st'),payment_status:val('o_ps'),shipping_method:val('o_sm')||null,actual_cost_egp:num('o_ac'),actual_shipping_cost_egp:num('o_as'),payment_fees_egp:num('o_pf')||0,other_expenses_egp:num('o_oe')||0,return_cost_egp:num('o_rc')||0};
  const r=await db.from('orders').update(upd).eq('id',o.id);if(r.error)return toast(fmtErr(r.error));
  const car=val('o_car'),tr=val('o_tr'),sh=(o.shipments||[])[0];
  if(car||tr){const row={order_id:o.id,carrier:car||null,tracking_no:tr||null},r2_=sh?await db.from('shipments').update(row).eq('id',sh.id):await db.from('shipments').insert(row);if(r2_.error)return toast(fmtErr(r2_.error))}
  closeM();toast('تم الحفظ ✅',1);ords();
}

/* ===== الإعدادات ===== */
async function sett(){
  main(loading);
  const q=await Promise.all([db.from('shipping_rules').select('*').eq('country_code','EG').order('id'),db.from('payment_methods').select('*').order('sort'),db.from('store_settings').select('*'),db.from('currencies').select('*').order('code'),db.from('regions').select('name_ar').eq('country_code','EG').order('name_ar')]);
  for(const r of q)if(r.error)return main(errH(r.error));
  S={ship:q[0].data,pay:q[1].data,set:Object.fromEntries(q[2].data.map(x=>[x.key,x.value])),cur:q[3].data,reg:q[4].data.map(x=>x.name_ar)};
  const st=k=>S.set[k]==null?'':S.set[k];
  const pages=[['page_about','من نحن'],['page_ship','سياسة الشحن'],['page_ret','الاستبدال والاسترجاع'],['page_priv','سياسة الخصوصية'],['page_faq','الأسئلة الشائعة']];
  main(`<h2>الإعدادات</h2>
  <div class="box"><h3>🏪 بيانات المتجر</h3><label>اسم المتجر</label><input id="s_store_name" value="${esc(st('store_name'))}"><label>رقم واتساب المتجر</label><input id="s_whatsapp" dir="ltr" value="${esc(st('whatsapp'))}">
  ${pages.map(p=>`<label>${p[1]}</label><textarea id="s_${p[0]}" rows="3">${esc(st(p[0]))}</textarea>`).join('')}<button data-a="ssets">حفظ بيانات المتجر</button></div>
  <div class="box"><h3>🚚 الشحن داخل مصر</h3>${S.ship.map(r=>`<div class="box"><b>${r.region?esc(r.region):'كل المحافظات (الافتراضي)'}</b>
  <div class="g2"><div><label>السعر (جنيه)</label><input id="sp_${r.id}" type="number" step="any" value="${r.price}"></div><div><label>شركة الشحن</label><input id="sc_${r.id}" value="${esc(r.carrier||'')}"></div>
  <div><label>أقل مدة (أيام)</label><input id="sa_${r.id}" type="number" value="${r.eta_min_days??''}"></div><div><label>أكبر مدة (أيام)</label><input id="sb_${r.id}" type="number" value="${r.eta_max_days??''}"></div></div>
  <label><input type="checkbox" id="sx_${r.id}" ${r.is_active?'checked':''}> مفعّل</label><div class="row"><button data-a="ssave" data-v="${r.id}">حفظ</button>${r.region?`<button class="r" data-a="sdel" data-v="${r.id}">${dc==='s'+r.id?'تأكيد الحذف؟':'حذف'}</button>`:''}</div></div>`).join('')||'<div class="no">مفيش سعر شحن! الطلبات هتترفض لحد ما تضيف سعر.</div>'}
  <div class="box"><b>إضافة سعر لمحافظة معينة</b><label>المحافظة</label><select id="n_reg">${S.reg.map(x=>`<option>${esc(x)}</option>`).join('')}</select><label>السعر (جنيه)</label><input id="n_price" type="number" step="any"><button data-a="sadd">إضافة</button></div>
  ${S.ship.some(r=>!r.region)?'':'<div class="box"><b>إضافة السعر الافتراضي لكل المحافظات</b><label>السعر (جنيه)</label><input id="d_price" type="number" step="any"><button data-a="sdef">إضافة</button></div>'}</div>
  <div class="box"><h3>💳 وسائل الدفع</h3>${S.pay.map(p=>`<div class="box"><label><input type="checkbox" id="pe_${p.code}" ${p.enabled?'checked':''}> <b>${esc(p.name_ar)}</b></label><label>تعليمات للعميل (مثلاً رقم فودافون كاش)</label><textarea id="pi_${p.code}" rows="2">${esc(p.instructions||'')}</textarea><button data-a="spay" data-v="${p.code}">حفظ</button></div>`).join('')}</div>
  <div class="box"><h3>💱 أسعار العملات (كام جنيه = 1 وحدة)</h3><div class="mu">بتتحوّل بيها تكلفة الموردين. مثال: 1 دولار = كام جنيه.</div>${S.cur.filter(c=>c.code!=='EGP').map(c=>`<label>1 ${esc(c.name_ar)} (${c.code}) = كام جنيه</label><input id="cr_${c.code}" type="number" step="any" inputmode="decimal" value="${c.egp_per_unit??''}">`).join('')}<button data-a="scur">حفظ الأسعار</button></div>
  <div class="box"><h3>👤 حسابك</h3><div>${esc(me.email)} · ${me.role==='admin'?'مدير':'موظف'}</div></div>`);
}
async function ssets(){
  const keys=['store_name','whatsapp','page_about','page_ship','page_ret','page_priv','page_faq'];
  const r=await db.from('store_settings').upsert(keys.map(k=>({key:k,value:val('s_'+k),is_public:true})),{onConflict:'key'});
  r.error?toast(fmtErr(r.error)):toast('تم الحفظ ✅',1);
}
async function ssave(id){
  const r=await db.from('shipping_rules').update({price:num('sp_'+id)||0,carrier:val('sc_'+id)||null,eta_min_days:num('sa_'+id),eta_max_days:num('sb_'+id),is_active:$('#sx_'+id).checked}).eq('id',id);
  r.error?toast(fmtErr(r.error)):toast('تم الحفظ ✅',1);
}

/* ===== الأحداث ===== */
const A={
  login:async()=>{const em=val('em'),pw=$('#pw').value;if(!em||!pw)return $('#lerr').textContent='اكتب الإيميل والباسورد';$('#lerr').textContent='جاري الدخول...';
    const s=await db.auth.signInWithPassword({email:em,password:pw});if(s.error)return $('#lerr').textContent='فشل الدخول: '+s.error.message;await enter(s.data.user)},
  out:async()=>{await db.auth.signOut();me=null;showLogin()},
  go:t=>go(t.dataset.v),close:closeM,
  padd:()=>openP(null),pedit:t=>openP(t.dataset.v),
  pcc:t=>{cur.cost_currency=t.dataset.v;t.parentNode.querySelectorAll('.chip').forEach(b=>b.classList.toggle('on',b===t));pinfo()},
  pcalc:()=>{const c=parseFloat($('#f_cost').value),mg=parseFloat($('#f_mg').value),r=rates[cur.cost_currency||'EGP'];if(!c||isNaN(mg)||!r)return toast('اكتب التكلفة وهامش الربح وتأكد من سعر الصرف');$('#f_price').value=Math.round(c*r*(1+mg/100));pinfo()},
  pimg:t=>{cur.images.splice(+t.dataset.v,1);drawImgs()},
  psave,
  pdel:async()=>{if(dc!==cur.id){dc=cur.id;$('[data-a=pdel]').textContent='اضغط تاني للتأكيد';return}const r=await db.from('products').delete().eq('id',cur.id);dc='';if(r.error)return toast(fmtErr(r.error));closeM();toast('تم الحذف',1);prods()},
  ofl:t=>{filt=t.dataset.v;drawO()},oopen:t=>openO(t.dataset.v),osave,
  ssets,ssave:t=>ssave(t.dataset.v),
  sdel:async t=>{const k='s'+t.dataset.v;if(dc!==k){dc=k;t.textContent='تأكيد الحذف؟';return}dc='';const r=await db.from('shipping_rules').delete().eq('id',t.dataset.v);r.error?toast(fmtErr(r.error)):(toast('تم الحذف',1),sett())},
  sadd:async()=>{const p=num('n_price');if(p==null)return toast('اكتب السعر');const r=await db.from('shipping_rules').insert({country_code:'EG',region:val('n_reg'),method:'store',price:p});r.error?toast(fmtErr(r.error)):(toast('تمت الإضافة ✅',1),sett())},
  sdef:async()=>{const p=num('d_price');if(p==null)return toast('اكتب السعر');const r=await db.from('shipping_rules').insert({country_code:'EG',region:null,method:'store',price:p});r.error?toast(fmtErr(r.error)):(toast('تمت الإضافة ✅',1),sett())},
  spay:async t=>{const c=t.dataset.v,r=await db.from('payment_methods').update({enabled:$('#pe_'+c).checked,instructions:val('pi_'+c)||null}).eq('code',c);r.error?toast(fmtErr(r.error)):toast('تم الحفظ ✅',1)},
  scur:async()=>{let bad=null;for(const c of S.cur.filter(x=>x.code!=='EGP')){const v=num('cr_'+c.code);if(v!=null&&!(v>0)){bad=c.code;break}const r=await db.from('currencies').update({egp_per_unit:v}).eq('code',c.code);if(r.error)return toast(fmtErr(r.error));if(v)rates[c.code]=v;else delete rates[c.code]}bad?toast('سعر غير صحيح: '+bad):toast('تم حفظ الأسعار ✅',1)}
};
document.addEventListener('click',e=>{const t=e.target.closest('[data-a]');if(t&&A[t.dataset.a])A[t.dataset.a](t)});
document.addEventListener('input',e=>{const t=e.target;if(t.id==='ps'){pq=t.value;drawP()}else if(t.id==='os'){oq=t.value;listO()}else if(t.hasAttribute&&t.hasAttribute('data-live'))pinfo()});
document.addEventListener('change',e=>{if(e.target.id==='f_files'&&e.target.files.length){upImgs([...e.target.files]);e.target.value=''}});
document.addEventListener('keydown',e=>{if(e.key==='Enter'&&(e.target.id==='pw'||e.target.id==='em'))A.login()});
$('#modal').addEventListener('click',e=>{if(e.target.id==='modal')closeM()});

(async()=>{const {data}=await db.auth.getSession();data.session?enter(data.session.user):showLogin()})();
</script></body></html>
