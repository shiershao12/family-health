<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover">
<meta name="theme-color" content="#0f9d7a">
<title>家庭健康助手</title>
<style>
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
html,body{margin:0;padding:0;}
body{
  font-family:-apple-system,BlinkMacSystemFont,"PingFang SC","Microsoft YaHei",sans-serif;
  background:#f2f5f7;color:#1f2937;font-size:15px;line-height:1.55;
  padding-top:calc(52px + env(safe-area-inset-top));
  padding-bottom:calc(24px + env(safe-area-inset-bottom));
}
/* 顶部栏 */
.topbar{
  position:fixed;top:0;left:0;right:0;z-index:100;
  min-height:52px;padding-top:env(safe-area-inset-top);
  background:linear-gradient(135deg,#0f9d7a,#0b7c60);
  color:#fff;display:flex;align-items:center;justify-content:space-between;
  padding-left:14px;padding-right:10px;box-shadow:0 2px 8px rgba(0,0,0,.12);
}
.brand{font-size:16px;font-weight:700;}
.top-actions{display:flex;gap:6px;align-items:center;}
.top-btn{
  background:rgba(255,255,255,.2);border:none;color:#fff;
  padding:6px 10px;border-radius:8px;font-size:12.5px;font-family:inherit;cursor:pointer;
}
.top-btn:active{opacity:.8;}
/* 页面容器 */
.page{padding:12px;}
.card{background:#fff;border-radius:14px;padding:14px;margin-bottom:12px;box-shadow:0 1px 4px rgba(0,0,0,.06);}
.card-title{font-size:15px;font-weight:700;margin-bottom:10px;display:flex;align-items:center;justify-content:space-between;gap:8px;}
.card-title .sub{font-size:12px;font-weight:400;color:#6b7280;}
.hint{font-size:12.5px;color:#6b7280;margin:0 0 10px;line-height:1.6;}
/* 成员条 */
.member-bar{
  display:flex;align-items:center;gap:10px;background:#fff;border-radius:14px;
  padding:12px 14px;margin-bottom:12px;box-shadow:0 1px 4px rgba(0,0,0,.06);
}
.avatar{
  width:40px;height:40px;border-radius:50%;background:linear-gradient(135deg,#0f9d7a,#0b7c60);
  color:#fff;display:flex;align-items:center;justify-content:center;font-weight:700;font-size:16px;flex-shrink:0;
}
.member-info{flex:1;min-width:0;}
.member-name{font-weight:700;font-size:15px;}
.member-meta{font-size:12px;color:#6b7280;margin-top:2px;}
/* 横向滑动提醒 */
.slider-wrap{position:relative;}
.slider{
  display:flex;gap:10px;overflow-x:auto;scroll-snap-type:x mandatory;
  padding-bottom:6px;scrollbar-width:none;
}
.slider::-webkit-scrollbar{display:none;}
.slide{
  flex:0 0 86%;scroll-snap-align:center;background:#fff;border-radius:14px;
  padding:14px;box-shadow:0 1px 4px rgba(0,0,0,.07);border-top:4px solid #0f9d7a;
}
.slide.warn{border-top-color:#f59e0b;}
.slide.danger{border-top-color:#dc2626;}
.slide.info{border-top-color:#2563eb;}
.slide-title{font-weight:700;font-size:15px;margin-bottom:6px;display:flex;align-items:center;gap:6px;}
.slide-body{font-size:13px;color:#374151;line-height:1.7;}
.slide-body p{margin:0 0 6px;}
.slide-body b{color:#111827;}
.dots{display:flex;justify-content:center;gap:6px;margin-top:6px;}
.dot{width:7px;height:7px;border-radius:50%;background:#d1d5db;transition:.2s;}
.dot.active{background:#0f9d7a;width:16px;border-radius:4px;}
.slider-tip{font-size:11.5px;color:#9ca3af;text-align:right;margin-top:2px;}
/* 功能入口网格 */
.feature-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;}
.feature-btn{
  background:#fff;border:none;border-radius:14px;padding:15px 12px;
  display:flex;flex-direction:column;align-items:flex-start;gap:6px;
  box-shadow:0 1px 4px rgba(0,0,0,.06);cursor:pointer;font-family:inherit;text-align:left;
}
.feature-btn:active{transform:scale(.98);}
.feature-btn .fic{font-size:23px;line-height:1;}
.feature-btn .ftitle{font-size:14.5px;font-weight:700;color:#1f2937;}
.feature-btn .fdesc{font-size:11.5px;color:#6b7280;line-height:1.4;}
/* 通用按钮 */
.btn{
  border:none;border-radius:10px;padding:11px 15px;font-size:14px;font-weight:600;
  cursor:pointer;background:#0f9d7a;color:#fff;font-family:inherit;
}
.btn:active{opacity:.85;}
.btn.ghost{background:#eef2f3;color:#374151;}
.btn.danger{background:#fee2e2;color:#dc2626;}
.btn.small{padding:7px 11px;font-size:12.5px;border-radius:8px;}
.btn.block{width:100%;display:block;}
/* 子页面头部 */
.sub-header{
  display:flex;align-items:center;gap:10px;margin-bottom:12px;
}
.back-btn{
  border:none;background:#fff;width:36px;height:36px;border-radius:10px;
  font-size:17px;cursor:pointer;box-shadow:0 1px 3px rgba(0,0,0,.08);font-family:inherit;
}
.sub-title{font-size:17px;font-weight:700;flex:1;}
/* 表单 */
.field{display:block;margin-bottom:11px;}
.field>span{display:block;font-size:12.5px;color:#6b7280;margin-bottom:4px;}
.field input,.field select,.field textarea{
  width:100%;border:1px solid #e5e7eb;border-radius:9px;padding:10px 11px;
  font-size:14.5px;font-family:inherit;background:#f9fafb;outline:none;
}
.field input:focus,.field select:focus,.field textarea:focus{border-color:#0f9d7a;background:#fff;}
.field-row{display:flex;gap:8px;}
.field-row .field{flex:1;}
/* 标签 */
.tags{display:flex;flex-wrap:wrap;gap:7px;}
.tag-btn{
  border:1px solid #e5e7eb;background:#fff;border-radius:16px;padding:6px 11px;
  font-size:12.5px;color:#374151;cursor:pointer;font-family:inherit;
}
.tag-btn.active{background:#ecfdf5;border-color:#0f9d7a;color:#0b7c60;font-weight:700;}
/* 结果框 */
.result-box{background:#f8fafc;border:1px solid #e2e8f0;border-radius:11px;padding:12px;margin-top:10px;font-size:13.5px;line-height:1.7;}
.result-box h4{margin:0 0 6px;font-size:14px;color:#0b7c60;}
.warn-box{background:#fef2f2;border:1px solid #fecaca;color:#b91c1c;border-radius:10px;padding:10px 12px;font-size:13px;margin-bottom:10px;}
/* 药箱项 */
.med-row{display:flex;justify-content:space-between;align-items:center;gap:8px;padding:10px 0;border-bottom:1px solid #f1f5f9;}
.med-row:last-child{border-bottom:none;}
.med-name{font-weight:700;font-size:14px;}
.med-sub{font-size:12px;color:#6b7280;margin-top:2px;}
.badge{font-size:11px;font-weight:700;padding:2px 7px;border-radius:8px;white-space:nowrap;}
.badge.red{background:#fee2e2;color:#dc2626;}
.badge.amber{background:#fef3c7;color:#92400e;}
.badge.green{background:#dcfce7;color:#166534;}
/* 体质问卷 */
.q-card{background:#f9fafb;border-radius:10px;padding:11px 12px;margin-bottom:8px;}
.q-title{font-size:13.5px;margin:0 0 7px;}
.q-opts{display:flex;flex-wrap:wrap;gap:6px;}
.q-opt{border:1px solid #e5e7eb;background:#fff;border-radius:8px;padding:5px 9px;font-size:12px;cursor:pointer;font-family:inherit;}
.q-opt.sel{background:#0f9d7a;color:#fff;border-color:#0f9d7a;font-weight:700;}
/* 查询列表 */
.search-row{display:flex;gap:8px;margin-bottom:10px;}
.search-row input{flex:1;border:1px solid #e5e7eb;border-radius:10px;padding:10px 12px;font-size:14.5px;background:#fff;outline:none;}
.item-card{background:#fff;border-radius:12px;padding:12px;margin-bottom:10px;box-shadow:0 1px 3px rgba(0,0,0,.05);}
.item-head{display:flex;justify-content:space-between;align-items:center;gap:8px;cursor:pointer;}
.item-name{font-weight:700;font-size:15px;}
.item-tag{font-size:11.5px;color:#0b7c60;background:#ecfdf5;padding:2px 7px;border-radius:8px;white-space:nowrap;}
.item-detail{display:none;margin-top:9px;padding-top:9px;border-top:1px solid #f1f5f9;font-size:13px;color:#374151;line-height:1.7;}
.item-detail.open{display:block;}
.item-detail p{margin:0 0 5px;}
.item-detail b{color:#111827;}
/* 模态 */
.modal-mask{position:fixed;inset:0;background:rgba(0,0,0,.5);z-index:200;display:flex;align-items:flex-end;justify-content:center;}
.modal{background:#fff;width:100%;max-width:560px;border-radius:18px 18px 0 0;padding:16px;max-height:90vh;overflow-y:auto;padding-bottom:calc(16px + env(safe-area-inset-bottom));}
.modal-head{font-size:16.5px;font-weight:700;margin-bottom:12px;display:flex;justify-content:space-between;align-items:center;}
.close{border:none;background:#f1f5f9;width:30px;height:30px;border-radius:50%;font-size:14px;color:#6b7280;cursor:pointer;font-family:inherit;}
.backup-text{width:100%;height:150px;border:1px solid #e5e7eb;border-radius:10px;padding:10px;font-size:12px;font-family:monospace;background:#f9fafb;}
/* Toast */
.toast{
  position:fixed;bottom:40px;left:50%;transform:translateX(-50%) translateY(16px);
  background:rgba(0,0,0,.82);color:#fff;padding:9px 16px;border-radius:18px;
  font-size:13px;opacity:0;transition:.25s;z-index:300;pointer-events:none;white-space:nowrap;
}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0);}
.disclaimer{background:#fffbeb;border:1px solid #fde68a;font-size:12px;color:#78350f;line-height:1.7;padding:11px 12px;border-radius:11px;margin-top:10px;}
</style>
</head>
<body>

<header class="topbar">
  <div class="brand">🏠 家庭健康助手</div>
  <div class="top-actions">
    <button class="top-btn" id="locBtn">📍 揭阳</button>
    <button class="top-btn" id="backupBtn">💾 备份</button>
  </div>
</header>

<main id="main" class="page"></main>
<div id="modalRoot"></div>

<script>
/* ============================================================
   家庭健康助手（严格按手写纸单结构）
   模块：选择成员、本地提醒滑动卡、症状自查、家庭药箱、
         中医体质自测、中药查询、西药查询、健康
   数据保存在 localStorage，支持导出/导入备份
   ============================================================ */

const $ = s => document.querySelector(s);
const uid = () => Date.now().toString(36) + Math.random().toString(36).slice(2, 7);
const esc = s => String(s == null ? '' : s).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const todayStr = () => {
  const d = new Date();
  return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`;
};
function toast(msg){
  const t = document.createElement('div');
  t.className = 'toast'; t.textContent = msg;
  document.body.appendChild(t);
  requestAnimationFrame(() => t.classList.add('show'));
  setTimeout(() => { t.classList.remove('show'); setTimeout(() => t.remove(), 250); }, 1900);
}

/* ---------------- 数据 ---------------- */
const STORE_KEY = 'family_health_tool_v1';
let state = {
  location: '广东省揭阳市',
  members: [],
  activeMemberId: null,
  medBox: [],
  tcmResults: {}
};
let currentView = 'home';

function loadState(){
  try{
    const raw = localStorage.getItem(STORE_KEY);
    if(raw){
      const d = JSON.parse(raw);
      state = Object.assign({
        location:'广东省揭阳市', members:[], activeMemberId:null, medBox:[], tcmResults:{}
      }, d);
    }
  }catch(e){ console.warn(e); }
  if(!state.members.length){
    const m = { id: uid(), name:'我', age:'30', gender:'男', note:'' };
    state.members.push(m);
    state.activeMemberId = m.id;
    saveState();
  }
  if(!state.activeMemberId || !state.members.some(m => m.id === state.activeMemberId)){
    state.activeMemberId = state.members[0].id;
  }
}
function saveState(){
  try{ localStorage.setItem(STORE_KEY, JSON.stringify(state)); }
  catch(e){ alert('保存失败，存储空间可能已满，请先到「备份」导出并清理。'); }
}
function activeMember(){
  return state.members.find(m => m.id === state.activeMemberId) || state.members[0];
}
function memberSummary(){
  const m = activeMember();
  return `${m.name}（${m.age || '?'}岁 · ${m.gender || '未填'}）`;
}

/* ---------------- 本地提醒（滑动卡数据） ---------------- */
function getLocalSlides(){
  const m = activeMember();
  const age = parseInt(m.age) || 30;
  const loc = state.location || '本地';

  let memberTip = '';
  if(age <= 12){
    memberTip = '儿童重点防流感、水痘、诺如病毒；发热时观察精神状态，避免自行滥用抗生素；勤洗手，少去密闭拥挤场所。';
  }else if(age >= 60){
    memberTip = '中老年重点防流感及并发症、心脑血管波动、跌倒；清晨起床慢一点，按时服药，出现胸痛、呼吸困难、意识模糊立即就医。';
  }else{
    memberTip = '成年人注意冬春季作息规律，少熬夜、少饮酒；出现持续发热、剧烈头痛、频繁呕吐或腹泻脱水要及时就医。';
  }

  return [
    {
      level:'warn',
      title:'本地提醒 · ' + loc,
      body:`
        <p><b>流感：</b>揭阳冬春季上升期，甲型H3N2为主，揭东区人民医院公开报道9—11月报告流感86例，较6—8月25例明显上升，高峰常在12月中下旬至次年1月初。</p>
        <p><b>诺如病毒：</b>10月至次年3月流行季，呕吐腹泻为主，学校和家庭聚集风险高。</p>
        <p><b>水痘：</b>11月至次年1月高发，发热伴皮疹，传染性强。</p>
        <p><b>蜂蜇伤：</b>揭阳日报近期报道多例市民被藏在衣物、衣柜里的蜂类蜇伤，收晾衣物先抖动检查。</p>
        <p><b>钩吻风险：</b>广东省疾控12月提示不采不食来源不明野生植物。</p>
      `
    },
    {
      level:'info',
      title:'季节案 · 冬春季常见病',
      body:`
        <p><b>呼吸道：</b>流感、普通感冒、支原体等，表现为发热、咽痛、咳嗽、乏力。</p>
        <p><b>消化道：</b>诺如、轮状、食物不洁，表现为呕吐、腹泻、腹痛。</p>
        <p><b>蚊媒病：</b>登革热、基孔肯雅热，12月仍需防蚊，发热伴关节痛、皮疹要告知叮咬史。</p>
        <p><b>心脑血管：</b>气温波动大，早晚注意保暖，规律监测血压。</p>
        <p><b>一氧化碳：</b>冬季洗澡注意通风，燃气热水器不要密闭使用。</p>
      `
    },
    {
      level:'warn',
      title:'本地案例 · 近期公开报道',
      body:`
        <p><b>流感集中上升：</b>揭东区人民医院数据，9—11月报告流感86例，比6—8月25例增加约3倍。</p>
        <p><b>蜂蜇伤多例：</b>揭阳日报报道近期多位市民被衣物、衣柜内的蜂类蜇伤。</p>
        <p><b>诺如聚集风险：</b>广东省疾控提示10月—次年3月为诺如流行季，学校托幼机构重点防范。</p>
        <p><b>断肠草误食：</b>省疾控提醒警惕钩吻等有毒植物，全株有毒。</p>
      `
    },
    {
      level:'info',
      title:'成员提醒 · ' + m.name,
      body:`
        <p><b>当前成员：</b>${esc(memberSummary())}</p>
        <p><b>重点提示：</b>${esc(memberTip)}</p>
        ${m.note ? `<p><b>备注：</b>${esc(m.note)}</p>` : ''}
      `
    },
    {
      level:'danger',
      title:'什么状态要立即就医',
      body:`
        <p><b>立即急诊：</b>呼吸困难、胸痛、意识不清、抽搐、剧烈头痛伴呕吐、频繁呕吐无法进水、便血或呕血、尿量明显减少。</p>
        <p><b>尽快就诊：</b>持续高热不退、精神差、皮疹迅速扩散、关节红肿热痛、被蜂蜇后全身肿胀。</p>
        <p><b>就医准备：</b>带上正在吃的药、既往病历、说明症状出现时间和接触史。</p>
      `
    }
  ];
}

/* ---------------- 症状自查数据 ---------------- */
const SYMPTOM_DATA = [
  { cat:'全身', name:'发热', causes:'感冒、流感、感染等', dept:'内科 / 发热门诊', care:'多喝温水、清淡饮食、休息', red:'持续高热不退、精神萎靡、抽搐、呼吸困难' },
  { cat:'全身', name:'乏力', causes:'感冒恢复期、睡眠不足、贫血、血糖异常等', dept:'内科', care:'规律作息，补充水分营养', red:'明显精神差、意识模糊、心慌气短' },
  { cat:'呼吸道', name:'咳嗽', causes:'感冒、流感、支气管炎、过敏等', dept:'呼吸内科', care:'避免过甜过咸辛辣，温水少量多次', red:'咳嗽超过2周、咯血、胸痛、呼吸困难' },
  { cat:'呼吸道', name:'咽痛', causes:'上呼吸道感染、咽炎', dept:'耳鼻喉科 / 内科', care:'温蜂蜜柠檬水，避免过烫过硬', red:'吞咽困难、呼吸不畅、高热不退' },
  { cat:'呼吸道', name:'鼻塞流涕', causes:'感冒、鼻炎、过敏', dept:'耳鼻喉科', care:'生理盐水洗鼻，注意保暖', red:'浓涕伴面部疼痛高热、呼吸急促' },
  { cat:'消化道', name:'呕吐', causes:'胃肠炎、诺如、食物不洁', dept:'消化内科 / 急诊', care:'少量多次补液，暂缓固体食物', red:'频繁呕吐无法进水、呕血、意识不清' },
  { cat:'消化道', name:'腹泻', causes:'诺如、轮状、食物不洁', dept:'消化内科', care:'含盐淀粉类熟食，注意补水', red:'便血、尿少、口干精神差、高热不退' },
  { cat:'消化道', name:'腹痛', causes:'胃肠炎、消化不良、妇科等', dept:'消化内科 / 急诊', care:'暂时清淡，观察疼痛位置变化', red:'剧烈腹痛、拒按、板状腹、便血' },
  { cat:'神经', name:'头痛', causes:'疲劳、感冒、血压波动', dept:'神经内科 / 内科', care:'休息补水，避免饮酒', red:'剧烈头痛、伴呕吐/意识不清/颈硬' },
  { cat:'神经', name:'头晕', causes:'血压波动、低血糖、疲劳', dept:'内科 / 神经内科', care:'先坐下休息，适量补水', red:'一侧肢体无力、言语不清、意识模糊' },
  { cat:'皮肤', name:'皮疹', causes:'过敏、水痘、蚊媒病等', dept:'皮肤科 / 发热门诊', care:'不要抓挠，避免辛辣海鲜', red:'伴高热、呼吸困难、皮疹迅速扩散' },
  { cat:'皮肤', name:'蜂蜇伤', causes:'蜜蜂/马蜂蜇伤', dept:'急诊 / 皮肤科', care:'卡片轻刮毒刺，不挤压、不用嘴吸', red:'呼吸困难、全身肿胀、头晕心慌' },
  { cat:'骨骼肌肉', name:'关节痛', causes:'劳累、流感、蚊媒病', dept:'内科 / 骨科', care:'注意休息，避免剧烈活动', red:'伴发热皮疹、关节红肿热痛明显' },
  { cat:'骨骼肌肉', name:'肌肉酸痛', causes:'流感、劳累、受凉', dept:'内科', care:'休息保暖，多喝水', red:'伴高热不退、尿色明显变深、无力' },
  { cat:'五官', name:'牙痛', causes:'龋齿、牙髓炎、智齿冠周炎', dept:'口腔科', care:'温盐水漱口，避免冷热刺激', red:'面部肿胀、张口困难、发热' },
  { cat:'五官', name:'眼睛红痛', causes:'结膜炎、疲劳、异物', dept:'眼科', care:'不要揉眼，注意卫生', red:'视力下降、眼痛剧烈、畏光流泪明显' }
];

/* ---------------- 家庭常备药模板 ---------------- */
const COMMON_MEDS = [
  { name:'布洛芬缓释胶囊', type:'西药', spec:'0.3g*20粒', usage:'退热止痛（按说明书）' },
  { name:'对乙酰氨基酚片', type:'西药', spec:'0.5g*12片', usage:'退热止痛（按说明书）' },
  { name:'蒙脱石散', type:'西药', spec:'3g*10袋', usage:'腹泻止泻' },
  { name:'口服补液盐III', type:'西药', spec:'5.125g*6袋', usage:'腹泻呕吐补液' },
  { name:'氯雷他定片', type:'西药', spec:'10mg*6片', usage:'过敏、瘙痒' },
  { name:'碘伏消毒液', type:'外用', spec:'100ml', usage:'皮肤消毒' },
  { name:'创可贴', type:'外用', spec:'20片', usage:'小伤口包扎' },
  { name:'藿香正气口服液', type:'中成药', spec:'10ml*10支', usage:'暑湿感冒、肠胃不适' },
  { name:'板蓝根颗粒', type:'中成药', spec:'10g*20袋', usage:'清热解毒（按说明书）' }
];

/* ---------------- 中医体质题库 ---------------- */
const TCM_TYPES = [
  { key:'平和质', desc:'阴阳气血调和，体态适中，精力充沛。', care:'均衡饮食、规律作息、适度运动。',
    qs:['精力充沛，不易疲劳','睡眠好，胃口好','适应环境能力较强'] },
  { key:'气虚质', desc:'元气不足，容易疲乏、气短、自汗。', care:'避免过劳，温和运动；可食山药、小米、红枣。',
    qs:['容易疲乏、气短','说话声音低弱','容易出汗、怕风'] },
  { key:'阳虚质', desc:'阳气不足，怕冷、手脚发凉。', care:'注意保暖，少吃生冷；适量姜枣茶。',
    qs:['怕冷、手脚发凉','吃凉的东西不舒服','喜欢热饮热食'] },
  { key:'阴虚质', desc:'阴液亏少，手足心热、口燥咽干。', care:'多喝水，少吃辛辣烧烤；可食银耳、百合、梨。',
    qs:['手心脚心发热、口干','皮肤或口唇偏干','容易心烦、睡不好'] },
  { key:'痰湿质', desc:'痰湿凝聚，腹部肥满、痰多胸闷。', care:'控制油腻甜食，多运动，清淡饮食。',
    qs:['腹部肥满松软','痰多、胸闷','口黏、身体沉重'] },
  { key:'湿热质', desc:'湿热内蕴，面垢油光、口苦、大便黏滞。', care:'少吃辛辣油腻，多吃蔬果，避免熬夜饮酒。',
    qs:['面部油腻、易生痤疮','口苦、大便黏滞','小便偏黄、身体困重'] },
  { key:'血瘀质', desc:'血行不畅，肤色晦暗、易有瘀斑。', care:'适度运动，避免久坐，注意保暖。',
    qs:['皮肤容易出现瘀斑','面色晦暗、口唇偏暗','身体固定部位易刺痛'] },
  { key:'气郁质', desc:'气机郁滞，多愁善感、情绪低落。', care:'多户外活动、规律作息，必要时寻求专业帮助。',
    qs:['多愁善感、情绪低落','容易紧张焦虑','常叹气、胸闷'] },
  { key:'特禀质', desc:'过敏体质，易打喷嚏、起风团。', care:'避开已知过敏原，随身备药，必要时就医。',
    qs:['容易过敏、打喷嚏','皮肤易起风团或划痕','换季容易鼻塞流涕'] }
];
const TCM_OPTS = ['没有','很少','有时','经常','总是'];

/* ---------------- 中药查询数据 ---------------- */
const HERB_DATA = [
  { name:'黄芪', cat:'补气', nature:'甘，微温；归脾、肺经', effect:'补气升阳，固表止汗，利水消肿', use:'气虚乏力、易感冒、自汗', caution:'阴虚火旺、湿热明显者慎用；不宜过量。', pair:'黄芪+红枣：日常益气；黄芪+枸杞：泡水代茶（适量）。' },
  { name:'人参', cat:'补气', nature:'甘、微苦，微温；归脾、肺、心经', effect:'大补元气，复脉固脱，补脾益肺', use:'体虚乏力、气短、津伤口渴', caution:'实热、高血压未控、感冒发热期不宜自行服用；不宜与藜芦同用。', pair:'人参需辨证使用，不建议自行大剂量进补。' },
  { name:'党参', cat:'补气', nature:'甘，平；归脾、肺经', effect:'健脾益肺，养血生津', use:'脾肺气虚、食少倦怠', caution:'气滞、火旺者慎用。', pair:'党参+山药+小米煮粥。' },
  { name:'当归', cat:'补血', nature:'甘、辛，温；归肝、心、脾经', effect:'补血活血，调经止痛，润肠通便', use:'血虚面色萎黄、月经不调、肠燥便秘', caution:'孕妇、出血倾向者慎用；腹泻者不宜大量。', pair:'当归+黄芪炖汤需少量、辨证使用。' },
  { name:'枸杞子', cat:'补阴', nature:'甘，平；归肝、肾经', effect:'滋补肝肾，益精明目', use:'肝肾阴虚、目干涩、腰膝酸软', caution:'脾虚便溏者不宜大量；感冒发热期暂缓。', pair:'枸杞+菊花泡水（适量）。' },
  { name:'红枣', cat:'补气', nature:'甘，温；归脾、胃经', effect:'补中益气，养血安神', use:'脾虚食少、乏力、气血不足', caution:'湿盛、痰多、血糖偏高者控制量。', pair:'红枣+小米+山药。' },
  { name:'山药', cat:'补气', nature:'甘，平；归脾、肺、肾经', effect:'补脾养胃，生津益肺，补肾涩精', use:'脾虚食少、腹泻、肺虚咳喘', caution:'便秘、湿热重者不宜过多。', pair:'山药+薏苡仁+莲子粥（适量）。' },
  { name:'茯苓', cat:'祛湿', nature:'甘、淡，平；归心、肺、脾、肾经', effect:'利水渗湿，健脾，宁心', use:'水肿、痰湿、脾虚食少、心悸', caution:'阴虚津亏者慎用大量。', pair:'茯苓+山药+薏苡仁。' },
  { name:'薏苡仁', cat:'祛湿', nature:'甘、淡，凉；归脾、胃、肺经', effect:'利水渗湿，健脾止泻，清热排脓', use:'湿重、脾虚腹泻、水肿', caution:'孕妇慎用；寒湿明显者不宜长期大量生用。', pair:'炒薏苡仁+赤小豆煮水（适量）。' },
  { name:'陈皮', cat:'理气', nature:'辛、苦，温；归脾、肺经', effect:'理气健脾，燥湿化痰', use:'腹胀、食欲差、痰多咳嗽', caution:'阴虚燥咳、口干者慎用。', pair:'陈皮+山楂+少量冰糖煮水。' },
  { name:'山楂', cat:'消食', nature:'酸、甘，微温；归脾、胃、肝经', effect:'消食健胃，行气散瘀', use:'肉食积滞、腹胀', caution:'胃酸过多、孕妇、胃溃疡者慎用。', pair:'山楂+陈皮少量泡水。' },
  { name:'金银花', cat:'清热', nature:'甘，寒；归肺、心、胃经', effect:'清热解毒，疏散风热', use:'风热感冒、咽痛', caution:'脾胃虚寒、腹泻者慎用；不宜长期当茶喝。', pair:'金银花+菊花少量泡水（短期）。' },
  { name:'菊花', cat:'清热', nature:'甘、苦，微寒；归肺、肝经', effect:'疏散风热，平肝明目，清热解毒', use:'目赤、风热感冒、头晕', caution:'脾胃虚寒者不宜长期大量。', pair:'菊花+枸杞适量。' },
  { name:'板蓝根', cat:'清热', nature:'苦，寒；归心、胃经', effect:'清热解毒，凉血利咽', use:'咽喉肿痛、风热感冒', caution:'体虚、脾胃虚寒者慎用；不宜预防性长期服用。', pair:'不建议长期当茶饮。' },
  { name:'蒲公英', cat:'清热', nature:'苦、甘，寒；归肝、胃经', effect:'清热解毒，消肿散结，利湿通淋', use:'咽喉肿痛、湿热', caution:'脾胃虚寒、腹泻者慎用。', pair:'短期少量泡水，不宜长期。' },
  { name:'酸枣仁', cat:'安神', nature:'甘、酸，平；归肝、胆、心经', effect:'养心补肝，宁心安神，敛汗', use:'失眠、心悸、虚汗', caution:'需辨证，痰湿重者慎用。', pair:'酸枣仁+百合+小米粥（适量）。' },
  { name:'百合', cat:'补阴', nature:'甘，寒；归心、肺经', effect:'养阴润肺，清心安神', use:'干咳、咽干、心烦失眠', caution:'风寒咳嗽、脾胃虚寒者慎用。', pair:'百合+银耳+雪梨。' },
  { name:'莲子', cat:'补气', nature:'甘、涩，平；归脾、肾、心经', effect:'补脾止泻，益肾涩精，养心安神', use:'脾虚腹泻、心悸失眠', caution:'大便干结者不宜过多。', pair:'莲子+山药+小米粥。' },
  { name:'生姜', cat:'解表', nature:'辛，微温；归肺、脾、胃经', effect:'解表散寒，温中止呕，化痰止咳', use:'风寒感冒、胃寒呕吐', caution:'阴虚火旺、痔疮、出血倾向者慎用；不宜晚上大量。', pair:'生姜+红枣少量煮水（风寒初起）。' },
  { name:'薄荷', cat:'解表', nature:'辛，凉；归肺、肝经', effect:'疏散风热，清利头目，利咽', use:'风热感冒、咽痛、头痛', caution:'体虚多汗者慎用；不宜久煎。', pair:'薄荷少量泡水，不宜长期。' }
];

/* ---------------- 西药查询数据 ---------------- */
const WEST_DRUG_DATA = [
  { name:'布洛芬', cat:'解热镇痛', use:'退热、头痛、牙痛、肌肉痛、痛经等', dose:'按说明书或医嘱；成人常用一次0.2—0.4g，间隔4—6小时', adverse:'胃部不适、恶心、皮疹；少数消化道出血', caution:'胃溃疡、消化道出血史、严重肝肾不全、妊娠晚期慎用/禁用；不要与同类退烧药叠加。' },
  { name:'对乙酰氨基酚', cat:'解热镇痛', use:'退热、轻中度疼痛', dose:'按说明书或医嘱；成人一次0.5g，间隔4—6小时，24小时不超2g（需看规格）', adverse:'过量可致肝损伤；皮疹', caution:'肝病、长期饮酒者慎用；不要与复方感冒药重复叠加。' },
  { name:'阿莫西林', cat:'抗生素', use:'敏感细菌感染（需医生判断）', dose:'遵医嘱', adverse:'腹泻、皮疹、过敏', caution:'青霉素过敏者禁用；病毒感染无效，不可自行滥用。' },
  { name:'头孢克肟', cat:'抗生素', use:'敏感细菌感染（需医生判断）', dose:'遵医嘱', adverse:'腹泻、皮疹', caution:'头孢/青霉素过敏史需告知医生；服药期间避免饮酒（尤其含甲硫四氮唑头孢）。' },
  { name:'阿奇霉素', cat:'抗生素', use:'支原体、部分细菌感染（需医生判断）', dose:'遵医嘱', adverse:'胃肠不适、心悸（少数）', caution:'心电图QT延长、肝病者慎用；不自行用于普通感冒。' },
  { name:'蒙脱石散', cat:'止泻', use:'急慢性腹泻', dose:'按说明书；与其他药间隔1—2小时', adverse:'便秘', caution:'腹泻关键是补液；儿童老人注意脱水。' },
  { name:'口服补液盐III', cat:'补液', use:'腹泻呕吐轻中度脱水', dose:'按说明书冲调，少量多次', adverse:'口味差、偶有恶心', caution:'严重脱水、意识差、无法进水需就医静脉补液。' },
  { name:'氯雷他定', cat:'抗过敏', use:'过敏性鼻炎、荨麻疹、瘙痒', dose:'成人常用10mg每日1次，按说明书', adverse:'口干、困倦（较少）', caution:'肝功能不全者调整；孕妇哺乳期咨询医生。' },
  { name:'西替利嗪', cat:'抗过敏', use:'过敏症状', dose:'按说明书；部分人嗜睡明显', adverse:'嗜睡、口干', caution:'开车或高空作业注意；肾功能不全调整。' },
  { name:'奥美拉唑', cat:'抑酸护胃', use:'反酸、胃痛、胃炎/溃疡（需评估）', dose:'按说明书或医嘱，餐前服', adverse:'头痛、腹泻、长期用影响营养吸收', caution:'长期用需医生评估；黑便呕血立即就医。' },
  { name:'多潘立酮', cat:'促胃动力', use:'腹胀、恶心、早饱', dose:'按说明书，短期使用', adverse:'口干、心悸（少数）', caution:'心脏病、QT延长者慎用；不宜长期。' },
  { name:'氨氯地平', cat:'降压', use:'高血压、心绞痛（需医生处方）', dose:'遵医嘱', adverse:'脚踝水肿、头痛、面部潮红', caution:'不可自行停药换药；监测血压。' },
  { name:'缬沙坦', cat:'降压', use:'高血压、心衰（需医生处方）', dose:'遵医嘱', adverse:'头晕、高钾（少数）', caution:'孕妇禁用；肾功能异常监测血钾肌酐。' },
  { name:'二甲双胍', cat:'降糖', use:'2型糖尿病（需医生处方）', dose:'遵医嘱随餐', adverse:'胃肠不适、维生素B12吸收影响', caution:'严重肾功能不全、缺氧状态慎用；造影检查前需告知医生。' },
  { name:'阿托伐他汀', cat:'降脂', use:'高胆固醇、心脑血管预防（需医生处方）', dose:'遵医嘱', adverse:'肌肉酸痛、肝酶升高（少数）', caution:'不明原因肌痛乏力及时就医；孕妇禁用。' },
  { name:'阿司匹林', cat:'抗血小板', use:'心脑血管预防（需医生处方）', dose:'遵医嘱', adverse:'胃出血、过敏、出血倾向', caution:'不要自行用于退烧；儿童病毒感染避免使用（瑞氏综合征风险）；有出血史慎用。' },
  { name:'沙丁胺醇气雾剂', cat:'平喘', use:'哮喘/喘息急性缓解', dose:'发作时按医嘱吸入', adverse:'心慌、手抖', caution:'频繁依赖说明控制不佳，需就医调整方案。' },
  { name:'孟鲁司特钠', cat:'平喘/抗过敏', use:'哮喘、过敏性鼻炎（需医生处方）', dose:'遵医嘱', adverse:'头痛、情绪睡眠变化（少数）', caution:'出现明显情绪行为异常及时告知医生。' },
  { name:'甲硝唑', cat:'抗菌', use:'部分厌氧菌、滴虫等（需医生判断）', dose:'遵医嘱', adverse:'恶心、口苦、金属味', caution:'服药期间及停药后3天内避免饮酒。' },
  { name:'左氧氟沙星', cat:'抗生素', use:'部分细菌感染（需医生判断）', dose:'遵医嘱', adverse:'胃肠不适、肌腱损伤（少数）、光敏', caution:'18岁以下、孕妇哺乳期一般禁用；不可自行用于感冒。' },
  { name:'乳果糖', cat:'通便', use:'慢性便秘', dose:'按说明书', adverse:'腹胀、排气增多', caution:'肠梗阻禁用；多喝水。' }
];

/* ---------------- 基础渲染：首页 ---------------- */
function renderHome(){
  const m = activeMember();
  const slides = getLocalSlides();
  const slideHtml = slides.map(s => `
    <div class="slide ${s.level}">
      <div class="slide-title">${esc(s.title)}</div>
      <div class="slide-body">${s.body}</div>
    </div>
  `).join('');

  return `
    <!-- 选择成员 -->
    <div class="member-bar">
      <div class="avatar">${esc((m.name || '?').slice(0,1))}</div>
      <div class="member-info">
        <div class="member-name">${esc(m.name)} <span style="font-size:12px;font-weight:400;color:#0f9d7a">当前成员</span></div>
        <div class="member-meta">年龄：${esc(m.age || '未填')} · 性别：${esc(m.gender || '未填')}${m.note ? ' · ' + esc(m.note) : ''}</div>
      </div>
      <button class="btn small ghost" data-action="openMembers">切换/管理</button>
    </div>

    <!-- 本地提醒滑动卡 -->
    <div class="card" style="padding:12px 10px 8px">
      <div class="card-title" style="padding:0 4px">
        <span>📍 ${esc(state.location)} · 本地提醒</span>
        <span class="sub" id="slideIndex">1/${slides.length}</span>
      </div>
      <div class="slider-wrap">
        <div class="slider" id="alertSlider">${slideHtml}</div>
        <div class="dots" id="alertDots">
          ${slides.map((_, i) => `<span class="dot ${i === 0 ? 'active' : ''}" data-idx="${i}"></span>`).join('')}
        </div>
        <div class="slider-tip">●○○○ 左右滑动查看</div>
      </div>
    </div>

    <!-- 6个核心功能 -->
    <div class="feature-grid">
      <button class="feature-btn" data-action="go" data-view="symptom">
        <span class="fic">🔍</span>
        <span class="ftitle">症状自查</span>
        <span class="fdesc">按症状查可能原因、挂号科室、就医信号</span>
      </button>
      <button class="feature-btn" data-action="go" data-view="medbox">
        <span class="fic">💊</span>
        <span class="ftitle">家庭药箱</span>
        <span class="fdesc">药品数量、有效期提醒，过期临期标色</span>
      </button>
      <button class="feature-btn" data-action="go" data-view="tcm">
        <span class="fic">🧘</span>
        <span class="ftitle">中医体质自测</span>
        <span class="fdesc">九种体质简化问卷，给调养方向</span>
      </button>
      <button class="feature-btn" data-action="go" data-view="herb">
        <span class="fic">🌿</span>
        <span class="ftitle">中药查询</span>
        <span class="fdesc">性味归经、功效、禁忌、常见搭配</span>
      </button>
      <button class="feature-btn" data-action="go" data-view="drug">
        <span class="fic">💉</span>
        <span class="ftitle">西药查询</span>
        <span class="fdesc">适应症、常规用法参考、禁忌警示</span>
      </button>
      <button class="feature-btn" data-action="go" data-view="health">
        <span class="fic">❤️</span>
        <span class="ftitle">健康</span>
        <span class="fdesc">急救常识、体检指标参考、冬季养生</span>
      </button>
    </div>

    <div class="disclaimer">
      <b>重要提示：</b>本工具用于家庭健康信息整理与查询参考，不是医疗器械，不替代医生诊断和处方。用药请遵医嘱或仔细阅读说明书；出现急症请立即拨打 120 或前往医院。
    </div>
  `;
}

/* ---------------- 子页面：症状自查 ---------------- */
let selectedSymptoms = new Set();
function renderSymptom(){
  const cats = [...new Set(SYMPTOM_DATA.map(x => x.cat))];
  let html = `
    <div class="sub-header">
      <button class="back-btn" data-action="go" data-view="home">←</button>
      <div class="sub-title">症状自查</div>
    </div>
    <div class="card">
      <p class="hint">点击你目前的症状（可多选），查看可能原因、建议科室和必须就医的信号。</p>
      ${cats.map(cat => `
        <div style="margin-bottom:10px">
          <div style="font-size:12.5px;color:#6b7280;margin-bottom:5px">${esc(cat)}</div>
          <div class="tags">
            ${SYMPTOM_DATA.filter(x => x.cat === cat).map(x => `
              <button class="tag-btn ${selectedSymptoms.has(x.name) ? 'active' : ''}" data-action="toggleSymptom" data-name="${esc(x.name)}">${esc(x.name)}</button>
            `).join('')}
          </div>
        </div>
      `).join('')}
      <div style="display:flex;gap:8px;margin-top:8px">
        <button class="btn block" data-action="checkSymptoms">查看结果</button>
        <button class="btn ghost" data-action="clearSymptoms">清空</button>
      </div>
    </div>
    <div id="symptomResult"></div>
  `;
  return html;
}

function renderSymptomResult(){
  const box = $('#symptomResult');
  if(!box) return;
  const names = [...selectedSymptoms];
  if(!names.length){
    box.innerHTML = '<div class="card"><div class="hint">请先选择至少一个症状。</div></div>';
    return;
  }
  const items = SYMPTOM_DATA.filter(x => names.includes(x.name));
  let html = '';
  const hasRed = items.some(x => /呼吸困难|意识|抽搐|便血|呕血|胸痛|剧烈/.test(x.red));
  if(hasRed){
    html += `<div class="warn-box">⚠️ 你选中的症状里包含需要高度警惕的情况，建议尽快就医或急诊，不要只在家观察。</div>`;
  }
  html += items.map(x => `
    <div class="card">
      <div class="card-title">${esc(x.name)} <span class="sub">建议科室：${esc(x.dept)}</span></div>
      <div class="result-box">
        <p><b>可能常见原因：</b>${esc(x.causes)}</p>
        <p><b>居家护理/饮食：</b>${esc(x.care)}</p>
        <p style="color:#dc2626"><b>这些情况要就医：</b>${esc(x.red)}</p>
      </div>
    </div>
  `).join('');
  html += `<div class="card"><div class="disclaimer">自查结果只是关键词参考，不是诊断。症状持续、加重或拿不准时请及时就医。</div></div>`;
  box.innerHTML = html;
  box.scrollIntoView({ behavior:'smooth', block:'start' });
}

/* ---------------- 子页面：家庭药箱 ---------------- */
function renderMedBox(){
  const meds = state.medBox.slice().sort((a,b) => (a.expire || '').localeCompare(b.expire || ''));
  const today = todayStr();
  const rows = meds.map(x => {
    let badge = '<span class="badge green">正常</span>';
    if(x.expire){
      const diff = Math.ceil((new Date(x.expire) - new Date(today)) / 864e5);
      if(diff < 0) badge = '<span class="badge red">已过期</span>';
      else if(diff <= 30) badge = `<span class="badge amber">${diff}天后过期</span>`;
    }
    return `
      <div class="med-row">
        <div>
          <div class="med-name">${esc(x.name)} <span style="font-size:11.5px;font-weight:400;color:#6b7280">${esc(x.type || '')}</span></div>
          <div class="med-sub">${esc(x.spec || '')} · 数量 ${esc(x.qty || '-')} · 有效期 ${esc(x.expire || '未填')}${x.place ? ' · ' + esc(x.place) : ''}</div>
        </div>
        <div style="display:flex;align-items:center;gap:6px">
          ${badge}
          <button class="btn small danger" data-action="delMed" data-id="${x.id}">删</button>
        </div>
      </div>
    `;
  }).join('');

  return `
    <div class="sub-header">
      <button class="back-btn" data-action="go" data-view="home">←</button>
      <div class="sub-title">家庭药箱</div>
    </div>
    <div class="card">
      <div class="card-title">新增药品</div>
      <label class="field"><span>药品名称</span><input type="text" id="medName" placeholder="如 布洛芬缓释胶囊"></label>
      <div class="field-row">
        <label class="field"><span>类型</span><select id="medType">
          <option>西药</option><option>中成药</option><option>中药饮片</option><option>外用药</option><option>其他</option>
        </select></label>
        <label class="field"><span>数量</span><input type="number" id="medQty" placeholder="1"></label>
      </div>
      <div class="field-row">
        <label class="field"><span>规格</span><input type="text" id="medSpec" placeholder="如 0.3g*20粒"></label>
        <label class="field"><span>有效期至</span><input type="date" id="medExpire"></label>
      </div>
      <label class="field"><span>存放位置/备注</span><input type="text" id="medPlace" placeholder="如 客厅抽屉 / 儿童勿碰"></label>
      <button class="btn block" data-action="addMed">加入药箱</button>
    </div>

    <div class="card">
      <div class="card-title">一键加入常备药模板</div>
      <p class="hint">点一下加入（有效期需你自己补填）。</p>
      <div class="tags">
        ${COMMON_MEDS.map((x,i) => `<button class="tag-btn" data-action="quickMed" data-idx="${i}">+ ${esc(x.name)}</button>`).join('')}
      </div>
    </div>

    <div class="card">
      <div class="card-title">药箱清单 <span class="sub">${meds.length}种</span></div>
      ${meds.length ? rows : '<div class="hint">药箱还是空的，先在上面添加。</div>'}
    </div>
  `;
}

/* ---------------- 子页面：中医体质自测 ---------------- */
let tcmAnswers = {};
function renderTCM(){
  const m = activeMember();
  const last = state.tcmResults[m.id];
  let html = `
    <div class="sub-header">
      <button class="back-btn" data-action="go" data-view="home">←</button>
      <div class="sub-title">中医体质自测</div>
    </div>
    ${last ? `<div class="card"><b>${esc(m.name)} 上次结果：</b>${esc(last.type)}（${esc(last.date)}）</div>` : ''}
    <div class="card">
      <p class="hint">共27题，按最近一年的感受选择。结果按简化转化分计算，仅作调养参考，不是诊断。</p>
      ${TCM_TYPES.map((t, ti) => `
        <div style="margin-bottom:12px">
          <div style="font-size:13px;font-weight:700;color:#0b7c60;margin-bottom:6px">${esc(t.key)}</div>
          ${t.qs.map((q, qi) => `
            <div class="q-card">
              <p class="q-title">${ti+1}.${qi+1} ${esc(q)}</p>
              <div class="q-opts">
                ${TCM_OPTS.map((o, oi) => `
                  <button class="q-opt" data-action="tcmPick" data-ti="${ti}" data-qi="${qi}" data-val="${oi+1}">${o}</button>
                `).join('')}
              </div>
            </div>
          `).join('')}
        </div>
      `).join('')}
      <button class="btn block" data-action="tcmSubmit">提交并查看结果</button>
    </div>
    <div id="tcmResultBox"></div>
  `;
  return html;
}

function tcmPick(ti, qi, val){
  tcmAnswers[`${ti}-${qi}`] = val;
  document.querySelectorAll(`.q-opt[data-ti="${ti}"][data-qi="${qi}"]`).forEach(b => {
    b.classList.toggle('sel', Number(b.dataset.val) === Number(val));
  });
}

function tcmSubmit(){
  const scores = {};
  let answered = 0;
  TCM_TYPES.forEach((t, ti) => {
    let raw = 0;
    t.qs.forEach((_, qi) => {
      const v = tcmAnswers[`${ti}-${qi}`] || 0;
      if(v) answered++;
      raw += v;
    });
    const n = t.qs.length;
    scores[t.key] = Math.round(((raw - n) / (n * 4)) * 100);
  });
  if(answered < TCM_TYPES.length * 2){
    if(!confirm('还有不少题没选，结果可能不准确，仍要查看吗？')) return;
  }
  const bias = Object.entries(scores).filter(([k]) => k !== '平和质').sort((a,b) => b[1] - a[1]);
  const top = bias[0];
  let resultType = '';
  if(scores['平和质'] >= 60 && top[1] < 40) resultType = '平和质';
  else if(top[1] >= 40) resultType = top[0] + '（是）';
  else if(top[1] >= 30) resultType = top[0] + '（倾向是）';
  else resultType = '平和质（基本是）';

  const m = activeMember();
  state.tcmResults[m.id] = { type: resultType, scores, date: todayStr() };
  saveState();

  const topInfo = TCM_TYPES.find(x => x.key === top[0]) || TCM_TYPES[0];
  $('#tcmResultBox').innerHTML = `
    <div class="card">
      <div class="card-title">${esc(m.name)} 的体质结果</div>
      <div class="result-box">
        <h4>${esc(resultType)}</h4>
        <p><b>主要倾向：</b>${esc(topInfo.desc)}</p>
        <p><b>调养方向：</b>${esc(topInfo.care)}</p>
        <p style="margin-top:6px"><b>各体质分数：</b>${Object.entries(scores).map(([k,v]) => `${esc(k)} ${v}`).join(' / ')}</p>
        <p style="color:#6b7280;font-size:12px;margin-top:6px">简化自测，不替代中医师面诊。</p>
      </div>
    </div>
  `;
  $('#tcmResultBox').scrollIntoView({ behavior:'smooth' });
}

/* ---------------- 子页面：中药查询 / 西药查询 ---------------- */
let herbFilter = '全部';
let herbKeyword = '';
let drugFilter = '全部';
let drugKeyword = '';

function renderHerb(){
  const cats = ['全部', ...new Set(HERB_DATA.map(x => x.cat))];
  const list = HERB_DATA.filter(x => {
    const okCat = herbFilter === '全部' || x.cat === herbFilter;
    const kw = herbKeyword.trim().toLowerCase();
    const okKw = !kw || (x.name + x.effect + x.use + x.cat).toLowerCase().includes(kw);
    return okCat && okKw;
  });
  return `
    <div class="sub-header">
      <button class="back-btn" data-action="go" data-view="home">←</button>
      <div class="sub-title">中药查询</div>
    </div>
    <div class="card">
      <div class="search-row">
        <input id="herbSearch" type="text" placeholder="搜中药名、功效，如 黄芪 清热" value="${esc(herbKeyword)}">
        <button class="btn small" data-action="searchHerb">搜索</button>
      </div>
      <div class="tags">
        ${cats.map(c => `<button class="tag-btn ${herbFilter===c?'active':''}" data-action="filterHerb" data-cat="${esc(c)}">${esc(c)}</button>`).join('')}
      </div>
    </div>
    <div id="herbList">
      ${list.length ? list.map(x => `
        <div class="item-card">
          <div class="item-head" data-action="toggleDetail">
            <span class="item-name">${esc(x.name)}</span>
            <span class="item-tag">${esc(x.cat)}</span>
          </div>
          <div class="item-detail">
            <p><b>性味归经：</b>${esc(x.nature)}</p>
            <p><b>功效：</b>${esc(x.effect)}</p>
            <p><b>常见用途：</b>${esc(x.use)}</p>
            <p><b>禁忌/注意：</b>${esc(x.caution)}</p>
            <p><b>常见搭配：</b>${esc(x.pair)}</p>
          </div>
        </div>
      `).join('') : '<div class="card"><div class="hint">没有找到相关中药。</div></div>'}
    </div>
  `;
}

function renderDrug(){
  const cats = ['全部', ...new Set(WEST_DRUG_DATA.map(x => x.cat))];
  const list = WEST_DRUG_DATA.filter(x => {
    const okCat = drugFilter === '全部' || x.cat === drugFilter;
    const kw = drugKeyword.trim().toLowerCase();
    const okKw = !kw || (x.name + x.use + x.cat).toLowerCase().includes(kw);
    return okCat && okKw;
  });
  return `
    <div class="sub-header">
      <button class="back-btn" data-action="go" data-view="home">←</button>
      <div class="sub-title">西药查询</div>
    </div>
    <div class="card">
      <div class="search-row">
        <input id="drugSearch" type="text" placeholder="搜药名、用途，如 布洛芬 退烧" value="${esc(drugKeyword)}">
        <button class="btn small" data-action="searchDrug">搜索</button>
      </div>
      <div class="tags">
        ${cats.map(c => `<button class="tag-btn ${drugFilter===c?'active':''}" data-action="filterDrug" data-cat="${esc(c)}">${esc(c)}</button>`).join('')}
      </div>
    </div>
    <div id="drugList">
      ${list.length ? list.map(x => `
        <div class="item-card">
          <div class="item-head" data-action="toggleDetail">
            <span class="item-name">${esc(x.name)}</span>
            <span class="item-tag">${esc(x.cat)}</span>
          </div>
          <div class="item-detail">
            <p><b>适应症/用途：</b>${esc(x.use)}</p>
            <p><b>常规用法参考：</b>${esc(x.dose)}</p>
            <p><b>常见不良反应：</b>${esc(x.adverse)}</p>
            <p style="color:#dc2626"><b>禁忌/警示：</b>${esc(x.caution)}</p>
          </div>
        </div>
      `).join('') : '<div class="card"><div class="hint">没有找到相关西药。</div></div>'}
    </div>
    <div class="card"><div class="disclaimer">西药信息仅作常识参考，不能替代医生处方和药师指导。处方药必须遵医嘱；儿童、孕妇、哺乳期、肝肾功能异常者先咨询医生。</div></div>
  `;
}

/* ---------------- 子页面：健康 ---------------- */
function renderHealth(){
  return `
    <div class="sub-header">
      <button class="back-btn" data-action="go" data-view="home">←</button>
      <div class="sub-title">健康</div>
    </div>

    <div class="card">
      <div class="card-title">家庭急救常识</div>
      <div class="item-card">
        <div class="item-head" data-action="toggleDetail"><span class="item-name">蜂蜇伤</span><span class="item-tag">本地常见</span></div>
        <div class="item-detail">
          <p>1. 用卡片边缘轻刮毒刺，不要挤压毒囊，不要用嘴吸。</p>
          <p>2. 清水冲洗，冷敷缓解肿痛。</p>
          <p>3. 出现呼吸困难、全身肿胀、头晕心慌，立即就医。</p>
          <p>4. 收晾衣物先抖动检查，衣柜闲置衣物穿前翻看。</p>
        </div>
      </div>
      <div class="item-card">
        <div class="item-head" data-action="toggleDetail"><span class="item-name">腹泻呕吐防脱水</span><span class="item-tag">诺如高发</span></div>
        <div class="item-detail">
          <p>1. 少量多次喝口服补液盐或淡盐水，不要只喝白水。</p>
          <p>2. 频繁呕吐无法进水、尿量明显减少、口干精神差、便血，立即就医。</p>
          <p>3. 肥皂流动水洗手，贝类彻底煮熟，不喝生水。</p>
        </div>
      </div>
      <div class="item-card">
        <div class="item-head" data-action="toggleDetail"><span class="item-name">发热处理</span><span class="item-tag">流感季</span></div>
        <div class="item-detail">
          <p>1. 多喝水、休息、清淡饮食。</p>
          <p>2. 退烧药不要叠加同类成分，按说明书或医嘱。</p>
          <p>3. 持续高热不退、呼吸困难、精神萎靡、抽搐，立即就医。</p>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-title">常用指标参考</div>
      <div class="result-box">
        <p><b>体温：</b>腋下正常约36—37℃；≥37.3℃提示发热。</p>
        <p><b>血压：</b>一般正常&lt;120/80 mmHg；≥140/90 mmHg偏高（非同日多次测量并就医评估）。</p>
        <p><b>空腹血糖：</b>一般3.9—6.1 mmol/L；≥7.0需就医复查。</p>
        <p><b>血氧：</b>一般≥95%；&lt;95%需警惕，结合症状就医。</p>
        <p><b>心率：</b>静息一般60—100次/分。</p>
      </div>
    </div>

    <div class="card">
      <div class="card-title">BMI 简易计算</div>
      <div class="field-row">
        <label class="field"><span>身高 cm</span><input type="number" id="bmiH" placeholder="170"></label>
        <label class="field"><span>体重 kg</span><input type="number" step="any" id="bmiW" placeholder="65"></label>
      </div>
      <button class="btn block" data-action="calcBMI">计算 BMI</button>
      <div id="bmiOut" style="margin-top:10px"></div>
    </div>

    <div class="card">
      <div class="card-title">冬春季养生原则</div>
      <div class="result-box">
        <p>1. 作息规律，少熬夜，注意保暖，早晚温差大及时加衣。</p>
        <p>2. 饮食清淡均衡，少辛辣油腻，多喝温水；不采食来源不明野生植物。</p>
        <p>3. 勤洗手、常通风，流感季少去密闭拥挤场所，重点人群可咨询接种流感疫苗。</p>
        <p>4. 居家清积水防蚊，燃气热水器洗澡保持通风。</p>
      </div>
    </div>
  `;
}

/* ---------------- 成员管理 ---------------- */
function openMembersModal(editId){
  const m = editId ? state.members.find(x => x.id === editId) : { name:'', age:'', gender:'男', note:'' };
  openModal(`
    <div class="modal-head">${editId ? '编辑成员' : '添加成员'} <button class="close" data-action="closeModal">✕</button></div>
    <form id="memberForm">
      <label class="field"><span>名字</span><input type="text" name="name" value="${esc(m.name)}" required placeholder="如 爸爸"></label>
      <div class="field-row">
        <label class="field"><span>年龄</span><input type="number" name="age" value="${esc(m.age || '')}" placeholder="如 35"></label>
        <label class="field"><span>性别</span><select name="gender">
          ${['男','女','其他'].map(g => `<option ${m.gender===g?'selected':''}>${g}</option>`).join('')}
        </select></label>
      </div>
      <label class="field"><span>备注（慢病/过敏等）</span><input type="text" name="note" value="${esc(m.note || '')}" placeholder="可选"></label>
      ${editId && state.members.length > 1 ? `<button type="button" class="btn danger block" data-action="delMember" data-id="${m.id}" style="margin-bottom:8px">删除此成员</button>` : ''}
      <button type="submit" class="btn block">保存</button>
    </form>
  `);
  $('#memberForm').addEventListener('submit', e => {
    e.preventDefault();
    const fd = new FormData(e.target);
    const obj = {
      name: (fd.get('name') || '').trim(),
      age: (fd.get('age') || '').trim(),
      gender: fd.get('gender'),
      note: (fd.get('note') || '').trim()
    };
    if(!obj.name){ alert('请填写名字'); return; }
    if(editId){
      Object.assign(state.members.find(x => x.id === editId), obj);
    }else{
      const nm = Object.assign({ id: uid() }, obj);
      state.members.push(nm);
      state.activeMemberId = nm.id;
    }
    saveState();
    closeModal();
    render();
    toast('已保存');
  });
}

function openMemberListModal(){
  const list = state.members.map(m => `
    <div class="med-row" data-action="switchMember" data-id="${m.id}" style="cursor:pointer">
      <div>
        <div class="med-name">${esc(m.name)} ${m.id === state.activeMemberId ? '<span style="color:#0f9d7a;font-size:12px">（当前）</span>' : ''}</div>
        <div class="med-sub">年龄 ${esc(m.age || '未填')} · 性别 ${esc(m.gender || '未填')}${m.note ? ' · ' + esc(m.note) : ''}</div>
      </div>
      <button class="btn small ghost" data-action="editMember" data-id="${m.id}">编辑</button>
    </div>
  `).join('');
  openModal(`
    <div class="modal-head">选择成员 <button class="close" data-action="closeModal">✕</button></div>
    <div style="margin-bottom:10px">${list}</div>
    <button class="btn block" data-action="addMember">➕ 添加成员</button>
  `);
}

/* ---------------- 地理位置 ---------------- */
function openLocationModal(){
  openModal(`
    <div class="modal-head">设置所在地 <button class="close" data-action="closeModal">✕</button></div>
    <p class="hint">填写你的市/区/镇，用于本地提醒展示。</p>
    <label class="field"><span>所在地</span><input type="text" id="locInput" value="${esc(state.location)}" placeholder="如 广东省揭阳市"></label>
    <button class="btn block" data-action="saveLocation">保存</button>
  `);
}

/* ---------------- 备份导出/导入 ---------------- */
function exportFile(){
  const json = JSON.stringify(state, null, 2);
  const blob = new Blob([json], { type:'application/json' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `家庭健康备份_${todayStr()}.json`;
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  setTimeout(() => URL.revokeObjectURL(url), 1500);
  toast('已开始下载；微信不行就用粘贴文本');
}
function exportText(){
  const json = JSON.stringify(state);
  openModal(`
    <div class="modal-head">备份文本 <button class="close" data-action="closeModal">✕</button></div>
    <p class="hint">长按全选复制，保存到微信收藏或备忘录。</p>
    <textarea class="backup-text" id="backupText" readonly>${esc(json)}</textarea>
    <button class="btn block" data-action="copyBackup" style="margin-top:8px">复制全部</button>
  `);
  setTimeout(() => { const ta = $('#backupText'); if(ta){ ta.focus(); ta.select(); } }, 100);
}
let pendingImport = null;
function doImport(str){
  let d;
  try{ d = JSON.parse(str); }catch(e){ alert('备份格式错误，不是有效 JSON'); return; }
  if(!d || typeof d !== 'object'){ alert('备份内容无效'); return; }
  pendingImport = d;
  openModal(`
    <div class="modal-head">选择导入方式 <button class="close" data-action="closeModal">✕</button></div>
    <p class="hint">检测到 ${(d.members||[]).length} 个成员、${(d.medBox||[]).length} 条药品。</p>
    <button class="btn block" data-action="importMerge">合并导入（保留现有）</button>
    <button class="btn danger block" data-action="importOverwrite" style="margin-top:8px">覆盖导入（清空现有）</button>
  `);
}
function importMerge(){
  if(!pendingImport) return;
  const d = pendingImport;
  const ids = new Set([...state.members, ...state.medBox].map(x => x.id));
  (d.members||[]).forEach(m => { if(m && m.id && !ids.has(m.id)){ state.members.push(m); ids.add(m.id); } });
  (d.medBox||[]).forEach(x => { if(x && x.id && !ids.has(x.id)){ state.medBox.push(x); ids.add(x.id); } });
  state.tcmResults = Object.assign({}, state.tcmResults, d.tcmResults || {});
  pendingImport = null;
  saveState(); closeModal(); render(); toast('合并导入完成');
}
function importOverwrite(){
  if(!pendingImport) return;
  const d = pendingImport;
  state = Object.assign({
    location:'广东省揭阳市', members:[], activeMemberId:null, medBox:[], tcmResults:{}
  }, d);
  if(!state.members.length){
    const m = { id: uid(), name:'我', age:'30', gender:'男', note:'' };
    state.members.push(m); state.activeMemberId = m.id;
  }
  if(!state.activeMemberId || !state.members.some(m => m.id === state.activeMemberId)){
    state.activeMemberId = state.members[0].id;
  }
  pendingImport = null;
  saveState(); closeModal(); render(); toast('覆盖导入完成');
}
function importFile(){
  const input = document.createElement('input');
  input.type = 'file'; input.accept = '.json,application/json,text/plain';
  input.onchange = () => {
    const f = input.files[0]; if(!f) return;
    const r = new FileReader();
    r.onload = () => doImport(r.result);
    r.readAsText(f);
  };
  input.click();
}
function importText(){
  openModal(`
    <div class="modal-head">粘贴备份文本 <button class="close" data-action="closeModal">✕</button></div>
    <p class="hint">把之前复制的备份文本粘贴到这里。</p>
    <textarea class="backup-text" id="importTextArea" placeholder="粘贴 JSON 文本..."></textarea>
    <button class="btn block" data-action="importFromText" style="margin-top:8px">下一步</button>
  `);
}
function openBackupModal(){
  openModal(`
    <div class="modal-head">备份与恢复 <button class="close" data-action="closeModal">✕</button></div>
    <button class="btn block" data-action="exportFile">⬇️ 下载备份文件</button>
    <button class="btn ghost block" data-action="exportText" style="margin-top:8px">📋 显示备份文本（可复制）</button>
    <hr style="border:none;border-top:1px solid #eef2f3;margin:14px 0">
    <button class="btn block" data-action="importFile">📁 选择备份文件导入</button>
    <button class="btn ghost block" data-action="importText" style="margin-top:8px">📝 粘贴备份文本导入</button>
    <button class="btn danger block" data-action="clearAll" style="margin-top:14px">🗑️ 清空所有数据</button>
  `);
}

/* ---------------- 模态控制 ---------------- */
function openModal(html){
  $('#modalRoot').innerHTML = `<div class="modal-mask"><div class="modal">${html}</div></div>`;
  document.body.style.overflow = 'hidden';
}
function closeModal(){
  $('#modalRoot').innerHTML = '';
  document.body.style.overflow = '';
}

/* ---------------- 渲染主路由 ---------------- */
function render(){
  const main = $('#main');
  if(currentView === 'home') main.innerHTML = renderHome();
  else if(currentView === 'symptom') main.innerHTML = renderSymptom();
  else if(currentView === 'medbox') main.innerHTML = renderMedBox();
  else if(currentView === 'tcm') main.innerHTML = renderTCM();
  else if(currentView === 'herb') main.innerHTML = renderHerb();
  else if(currentView === 'drug') main.innerHTML = renderDrug();
  else if(currentView === 'health') main.innerHTML = renderHealth();

  // 首页滑动卡监听
  const slider = $('#alertSlider');
  if(slider){
    const dots = document.querySelectorAll('#alertDots .dot');
    const idxEl = $('#slideIndex');
    const slides = getLocalSlides();
    slider.addEventListener('scroll', () => {
      const cardW = slider.firstElementChild ? slider.firstElementChild.offsetWidth + 10 : 1;
      const idx = Math.max(0, Math.min(slides.length - 1, Math.round(slider.scrollLeft / cardW)));
      dots.forEach((d, i) => d.classList.toggle('active', i === idx));
      if(idxEl) idxEl.textContent = `${idx + 1}/${slides.length}`;
    }, { passive:true });
    dots.forEach(d => {
      d.addEventListener('click', () => {
        const i = Number(d.dataset.idx);
        const card = slider.children[i];
        if(card) slider.scrollTo({ left: card.offsetLeft - 10, behavior:'smooth' });
      });
    });
  }
  window.scrollTo(0, 0);
}

/* ---------------- 全局事件 ---------------- */
document.addEventListener('click', e => {
  const el = e.target.closest('[data-action]');
  if(!el) return;
  const a = el.dataset.action;

  if(a === 'go'){ currentView = el.dataset.view; render(); }
  else if(a === 'closeModal') closeModal();
  else if(a === 'openMembers') openMemberListModal();
  else if(a === 'addMember'){ closeModal(); openMembersModal(); }
  else if(a === 'editMember'){ e.stopPropagation(); closeModal(); openMembersModal(el.dataset.id); }
  else if(a === 'switchMember'){
    if(el.dataset.id){ state.activeMemberId = el.dataset.id; saveState(); closeModal(); render(); }
  }
  else if(a === 'delMember'){
    if(state.members.length <= 1){ alert('至少保留一个成员'); return; }
    if(!confirm('确定删除该成员？')) return;
    state.members = state.members.filter(x => x.id !== el.dataset.id);
    delete state.tcmResults[el.dataset.id];
    if(state.activeMemberId === el.dataset.id) state.activeMemberId = state.members[0].id;
    saveState(); closeModal(); render(); toast('已删除');
  }

  /* 症状 */
  else if(a === 'toggleSymptom'){
    const n = el.dataset.name;
    if(selectedSymptoms.has(n)) selectedSymptoms.delete(n);
    else selectedSymptoms.add(n);
    el.classList.toggle('active');
  }
  else if(a === 'checkSymptoms') renderSymptomResult();
  else if(a === 'clearSymptoms'){ selectedSymptoms.clear(); render(); }

  /* 药箱 */
  else if(a === 'addMed'){
    const name = $('#medName').value.trim();
    if(!name){ alert('请填写药品名称'); return; }
    state.medBox.push({
      id: uid(), name,
      type: $('#medType').value,
      qty: $('#medQty').value.trim(),
      spec: $('#medSpec').value.trim(),
      expire: $('#medExpire').value,
      place: $('#medPlace').value.trim()
    });
    saveState(); render(); toast('已加入药箱');
  }
  else if(a === 'quickMed'){
    const x = COMMON_MEDS[Number(el.dataset.idx)];
    state.medBox.push({ id: uid(), name:x.name, type:x.type, spec:x.spec, qty:'1', expire:'', place:'' });
    saveState(); render(); toast('已加入：' + x.name);
  }
  else if(a === 'delMed'){
    if(!confirm('删除这个药品？')) return;
    state.medBox = state.medBox.filter(x => x.id !== el.dataset.id);
    saveState(); render();
  }

  /* 体质 */
  else if(a === 'tcmPick') tcmPick(el.dataset.ti, el.dataset.qi, el.dataset.val);
  else if(a === 'tcmSubmit') tcmSubmit();

  /* 查询筛选 */
  else if(a === 'filterHerb'){ herbFilter = el.dataset.cat; render(); }
  else if(a === 'searchHerb'){ herbKeyword = ($('#herbSearch')?.value || '').trim(); render(); }
  else if(a === 'filterDrug'){ drugFilter = el.dataset.cat; render(); }
  else if(a === 'searchDrug'){ drugKeyword = ($('#drugSearch')?.value || '').trim(); render(); }
  else if(a === 'toggleDetail'){
    const card = el.closest('.item-card');
    const d = card?.querySelector('.item-detail');
    if(d) d.classList.toggle('open');
  }

  /* 健康 BMI */
  else if(a === 'calcBMI'){
    const h = parseFloat($('#bmiH').value), w = parseFloat($('#bmiW').value);
    if(!h || !w){ $('#bmiOut').innerHTML = '<div class="warn-box">请填写身高和体重</div>'; return; }
    const bmi = w / Math.pow(h/100, 2);
    let label = bmi < 18.5 ? '偏瘦' : bmi < 24 ? '正常' : bmi < 28 ? '超重' : '肥胖';
    $('#bmiOut').innerHTML = `<div class="result-box"><b>BMI：</b>${bmi.toFixed(1)} · ${label}<br><span style="font-size:12px;color:#6b7280">仅供参考，不替代医生评估。</span></div>`;
  }

  /* 位置 */
  else if(a === 'saveLocation'){
    const v = $('#locInput').value.trim();
    if(!v){ alert('请填写所在地'); return; }
    state.location = v; saveState(); closeModal(); render(); toast('已更新位置');
  }

  /* 备份 */
  else if(a === 'exportFile') exportFile();
  else if(a === 'exportText') exportText();
  else if(a === 'copyBackup'){
    const ta = $('#backupText'); if(!ta) return; ta.select();
    try{ document.execCommand('copy'); toast('已复制'); }catch(err){ toast('请长按复制'); }
  }
  else if(a === 'importFile') importFile();
  else if(a === 'importText') importText();
  else if(a === 'importFromText'){
    const v = $('#importTextArea')?.value.trim();
    if(!v){ alert('请粘贴备份文本'); return; }
    doImport(v);
  }
  else if(a === 'importMerge') importMerge();
  else if(a === 'importOverwrite'){
    if(!confirm('覆盖导入会清空现有数据，确定？')) return;
    importOverwrite();
  }
  else if(a === 'clearAll'){
    if(!confirm('确定清空所有数据？建议先导出备份！')) return;
    localStorage.removeItem(STORE_KEY);
    state = { location:'广东省揭阳市', members:[], activeMemberId:null, medBox:[], tcmResults:{} };
    loadState(); closeModal(); currentView = 'home'; render(); toast('已清空');
  }
});

/* 顶部按钮 */
$('#locBtn').addEventListener('click', openLocationModal);
$('#backupBtn').addEventListener('click', openBackupModal);

/* 遮罩关闭 */
$('#modalRoot').addEventListener('click', e => {
  if(e.target.classList.contains('modal-mask')) closeModal();
});

/* 回车搜索 */
document.addEventListener('keydown', e => {
  if(e.key !== 'Enter') return;
  if(e.target.id === 'herbSearch'){ herbKeyword = e.target.value.trim(); render(); }
  if(e.target.id === 'drugSearch'){ drugKeyword = e.target.value.trim(); render(); }
});

/* ---------------- 启动 ---------------- */
loadState();
// 顶部位置按钮同步显示
$('#locBtn').textContent = '📍 ' + (state.location.length > 4 ? state.location.slice(0, 4) : state.location);
render();
// 位置更新后刷新按钮文本
const origRender = render;
render = function(){
  $('#locBtn').textContent = '📍 ' + (state.location.length > 4 ? state.location.slice(0, 4) : state.location);
  origRender();
};
</script>
</body>
</html>
