# تحلیل Disassembly — `HCUsbSDK.dll` (HIKMICRO Mini2 V2)

**تاریخ:** 2026-11-14 · **دامپ:** `test_disassembly_1.txt` + `test_disassembly_2.txt`
**دامپ‌گر:** خروجی سه‌ستونی سبک x64dbg/xAnalyzer (آدرس | بایت | دستور | کامنت)

---

## ۰. تأیید دریافت فایل‌ها (پیش‌نیاز درخواستی)

| مورد | فایل ۱ | فایل ۲ |
|---|---|---|
| HTTP status | `200` | `200` |
| حجم | 20,617,287 بایت (19.7 MiB) | 24,484,458 بایت (23.3 MiB) |
| تعداد خط | **206,198** | **249,851** |
| اولین آدرس | `0x00007FFDBB0C1000` | `0x00007FFDBB1810D7` |
| آخرین آدرس | `0x00007FFDBB1810D4` | `0x00007FFDBB263FFF` |
| نوع محتوا | Disassembly خطی x64 (MSVC), CRLF | همان |

**ادغام:** خط آخر فایل ۱ (`…1810D4`) و خط اول فایل ۲ (`…1810D7`) دقیقاً پشت سر هم‌اند →
هیچ شکاف و هیچ خط تکراری وجود ندارد. مجموع = **456,049 خط** ≈ 41.2 MiB متن.
(تنها مصنوع: آخرین خط فایل ۲ یک خط ناقص/بازگشتی به `0x7FFDBB0C1000` است که داده نیست.)

**آیا واقعاً Disassembly است؟** بله. سه ستون، کدگذاری ماشین واقعی، سیمبل‌های
`hcusbsdk.<addr>`، رشته‌های UTF-8 مهندسی‌شده (`..\\..\\src\\access\\...`)، و
خطاهای `int3` بین توابع — همه نشانهٔ دامپ واقعی کد است، نه متن ساختگی.

### ۰.۱. پل آدرس مطلق ↔ RVA

از آنجا که هر چهار آدرس نسبی که داده بودید، **به‌صورت دقیق** مرز تابع در دامپ هستند،
مبنا قطعی است:

```
ImageBase = 0x7FFDBB000000        RVA = Address - 0x7FFDBB000000
```

| RVA ادعاشده | آدرس مطلق در دامپ | وضعیت |
|---|---|---|
| `0x1B0DD0` | `0x7FFDBB1B0DD0` | ✅ مرز تابع (شروع با `mov [rsp+18],rbx`) |
| `0x1E6790` | `0x7FFDBB1E6790` | ✅ مرز تابع `StreamCallBack::Update` |
| `0x1E69B0` | `0x7FFDBB1E69B0` | ✅ مرز تابع `StreamConversion::ConvertInputData` |
| `0x1F56C0` | `0x7FFDBB1F56C0` | ✅ مرز تابع `USB_StartStreamCallback` |

### ۰.۲. محدودهٔ پوشش دامپ — و آنچه **ندارد**

```
RVA 0x00C1000  ..  0x264000      (کد .text + جدول‌های پرش داخل .text)
```

⚠️ **نکتهٔ مهم:** رشته‌هایی که در کامنت‌ها می‌بینید در آدرس‌هایی مثل
`0x7FFDBB274300` (RVA `0x274300`) هستند که **بیرون از محدودهٔ دامپ** قرار دارند.
همچنین vtableها (`0x7FFDBB289E50`, `0x7FFDBB289F88`, …) و **جدول Export**
در دامپ موجود نیستند. یعنی: متن رشته‌ها در دست است، اما «کد» آن‌ها و
«رجیستری vtable» نه. این در بخش ۷ به «چه چیزی باید دوباره دامپ شود» تبدیل می‌شود.

تعداد مرز توابع بازیابی‌شده از دامپ: **31,010** (از اهداف `call/jmp` + ۲۶۶ مرز علامت‌خورده)
و ۹,۳۹۰ مرز مبتنی بر `int3`-padding.

---

## ۱. بدنهٔ `0x1B0DD0` — مسیر واقعی فریم از libuvc

این تابع همان callback داخلی است که libuvc صدا می‌زند. بدنهٔ کامل (RVA `0x1B0DD0`..`0x1B0E96`):

```asm
1B0DD0  mov  [rsp+18],rbx
1B0DD5  push rdi
1B0DD6  sub  rsp,0E0
1B0DE0  mov  rax,__security_cookie ; xor rax,rsp ; mov [rsp+D0],rax
1B0DEF  mov  rbx,rdx              ; rbx = pThis      (CUsbDriverLibuvc*)
1B0DF2  mov  rdi,rcx              ; rdi = pFrame     (uvc_frame*)
1B0DF5  test rdx,rdx
1B0DF8  jne  1B0E18
1B0DFA  lea  r9,"CUsbDriverLibuvc::StreamCallback, pThis == NULL"   ; 0x7FFDBB275008
1B0E11  call log(1, file, 0x37C, msg)
...
1B0E18  lea  rcx,[rsp+24] ; xor edx,edx ; r8d=0xAC ; mov [rsp+20],0
1B0E2D  call memset            ; ← صفر کردن 0xAC بایت ساختار خروجی در [rsp+20]
1B0E32  call GetTickCount
1B0E37  sub  eax,[rbx+58]                 ; اختلاف زمانی از آخرین فریم
1B0E3A  mov  [rsp+20],eax                 ; ═► packet+0x00 = tick delta (ms)
1B0E3E  mov  eax,[rdi+10]  ; mov [rsp+28],eax   ; ═► packet+0x08 = pFrame->+0x10
1B0E45  mov  eax,[rdi+14]  ; mov [rsp+2C],eax   ; ═► packet+0x0C = pFrame->+0x14
1B0E4C  mov  eax,[rdi+28]  ; mov [rsp+3C],eax   ; ═► packet+0x1C = pFrame->+0x28
1B0E53  mov  eax,[rdi+08]  ; mov [rsp+48],eax   ; ═► packet+0x28 = pFrame->+0x08  (طول)
1B0E5A  mov  rax,[rdi]     ; mov [rsp+40],rax   ; ═► packet+0x20 = pFrame->+0x00  (اشاره‌گر داده)
1B0E62  mov  rax,[rbx+48]                 ; callback نصب‌شده
1B0E66  test rax,rax ; je 1B0E76
1B0E6B  mov  rdx,[rbx+50]                 ; user ctx
1B0E6F  lea  rcx,[rsp+20]                 ; ← پارامتر اول: اشاره‌گر به packet
1B0E74  call rax                          ; cb(packet, ctx)
1B0E7B  call __security_check_cookie ; epilogue
```

### نتیجه‌گیری قطعی

1. **فرضیهٔ `packet+0x20 = pointer` و `packet+0x28 = length` تأیید شد** — و دقیقاً
   از `pFrame+0x00` و `pFrame+0x08` تغذیه می‌شود (یعنی ساختار libuvc محلی خود HIK).
2. **امضای واقعی**: `void CUsbDriverLibuvc::StreamCallback(uvc_frame* pFrame /*rcx*/, self* pThis /*rdx*/)`
   پس callback عمومی‌ای که `…1E6790` صدا می‌زند **همین نیست**؛ این یک لایهٔ پایین‌تر است.
   خودِ `…1B0DD0` همیشه یک `packet` می‌سازد و به `pThis->fn(pThis->ctx)` می‌دهد.
3. طول ثابت ساختار = **0xAC (۱۷۲) بایت**، فیلد `+0x04` با `memset` صفر می‌ماند
   (یعنی «نوع پیش‌فرض = ۰») و در لایهٔ بالاتر مقدار می‌گیرد.

### ۱.۱. چه کسی callback را نصب می‌کند؟ (`0x1B0380` = `InitGetStream`)

تنها xref به `0x1B0DD0` در `0x1B0680` است، داخل `CUsbDriverLibuvc::InitGetStream`:

```asm
1B03F8  mov [rax+48],r15        ; rax = driver-obj، r15 = arg3 = cb  ← نصب callback
1B03FC  mov [rax+50],rsi        ; rsi = arg4 = user ctx
...
1B05D1  cmp [r14+18E4],0 / ...
1B0679  mov rcx,[rbx+28] ; mov rcx,[rcx]      ; uvc_stream_ctrl
1B0680  lea rdx,[0x7FFDBB1B0DD0]              ; ← callback
1B0687  xor r9d,r9d
1B068A  mov r8,rbx                            ; user ctx
1B068D  mov [rsp+20],r13d                     ; iTransferNum
1B0692  call UvcStreamStartEx(ctrl, cb, ctx, 0, nTransfer)
```

و **فالبک پیش‌فرض فرمت** در همان تابع (این برای Mini2 V2 مهم است):

```asm
1B0428  mov  rax,[rdi] ; call [rax+A0]        ; اینترفیس GetVideoParam(model, &fmt)
1B0438  cmp  [rbp-80],r12d ; jne 1B045A
1B043E  mov  dword [rbp-80],65                ; پیش‌فرض: StreamType = 0x65
1B0445  mov  dword [rbp-7C],0F0               ; Width  = 240
1B044C  mov  dword [rbp-78],140               ; Height = 320
1B0453  mov  dword [rbp-74],1E                ; FPS    = 30
```

پس اگر مدل مقدار معتبر ندهد، درایور با `0x65 / 240×320 / 30fps` استریم را باز می‌کند.

---

## ۲. لایهٔ Stream: `Init` / `Update` / `ConvertInputData`

### ۲.۱. `StreamCallBack::Init` — `0x1E6710`

```asm
1E6710  mov [rsp+8],rbx ; push rdi ; sub rsp,20
1E671A  mov r9d,230                ; 0x230 = 560 بایت
1E6720  mov rbx,rdx                ; rdx = pCallbackParam
1E6726  mov r8,rdx                 ; src
1E6729  add rcx,180                ; dst = this+0x180
1E6733  call memcpy_s              ; memcpy_s(this+0x180, 0x230, param, 0x230)
1E6738  test rbx,rbx ; jne 1E676C
1E673D  ... "StreamCallBack::Init pCallbackParam == NULL"
1E676C  lea rdx,[0x7FFDBB1E6840]   ; ← thread proc = StreamCallBack::FCStreamCallBack
1E6773  mov r8d,1
1E6786  jmp  1E7CC0                ; CreateThread(this, proc, 1)
```

**نتیجه:** کل بلوک پارامتر callback (۰x230 بایت) در `this+0x180` کپی می‌شود و یک
**ترد اختصاصی** با ورودی `0x1E6840` ساخته می‌شود. پس `Update` از داخل این ترد صدا زده می‌شود.

### ۲.۲. `StreamCallBack::Update` — `0x1E6790` (تأیید کامل فرضیهٔ شما)

```asm
1E6790  sub rsp,28
1E6794  mov r9,r8                  ; r8 = packet , rcx = this
1E6797  test r8,r8 ; je 1E680B     ;  → "StreamCallBack::Update, Invalid Params"
1E679C  cmp  qword [r8+20],0 ; je 1E680B   ; ← packet->pData باید غیر NULL باشد
1E67A3  mov  edx,[r8+04]           ; packet->nStreamType
1E67A7  mov  eax,[rcx+188]         ; this->m_nStreamType  (از param+0x08)
1E67AD  cmp  edx,eax ; je 1E67E3   ; ← نوع منطبق ⇒ مستقیم به کاربر
1E67B1  add  eax,-65 ; cmp eax,4 ; ja 1E67C7      ; this->type ∈ [0x65..0x69] ?
1E67B9  cmp  edx,1 ; jne 1E67C7                   ; و packet->type == 1 ?
1E67BE  cmp  dword [rcx+190],0 ; jne 1E67E3       ; و flag «اجازهٔ فریم نوع ۱» روشن؟
1E67C7  mov  rcx,[rcx+10]          ; در غیر این صورت: observer/converter
1E67CE  je   1E6801
1E67D6  call [rax+18]              ; observer->vtable[0x18](packet)   ← مسیر تبدیل
1E67D9  mov  eax,1 ; ret

; ── مسیر تحویل مستقیم به callback کاربر ──────────────────────────────
1E67E3  mov  rax,[rcx+2A8]         ; pfnUserCallback   (param+0x128)
1E67EA  test rax,rax ; je 1E6801
1E67EF  mov  r8,[rcx+388]          ; pUserData         (param+0x208)
1E67F6  mov  ecx,[rcx+184]         ; nChannelId        (param+0x004)
1E67FC  mov  rdx,r9                ; packet
1E67FF  call rax                   ; cb(id, packet, user)
```

✅ **فرضیهٔ `void cb(int id, void* packet, void* user)` کاملاً درست بود** — و حالا
آفست‌های دقیق هم داریم. قانون مسیریابی:

* اگر `packet->nStreamType == این استریم` → **مستقیم به callback کاربر**.
* اگر این استریم از خانوادهٔ `0x65..0x69` باشد و `packet->type == 1` و flag روشن باشد →
  هم مستقیم به کاربر (این همان حالت «هم‌زمان YUV + فریم کمکی»).
* در غیر این صورت → به observer/مبدل (`this+0x10`, `vtable+0x18`) سپرده می‌شود.

### ۲.۳. `StreamCallBack::FCStreamCallBack` — `0x1E6840` (thread proc)

```asm
1E6840  mov r9,r8                      ; (int nEvent /*ecx*/, void* packet /*rdx*/, void* pThis /*r8*/)
1E684D  cmp qword [rdx+20],0 ; je 1E6889   ; "…FCStreamCallBack Invalid params"
1E6854  dec ecx ; je 1E6879            ; nEvent == 1
1E6858  dec ecx ; jne 1E68A6           ; nEvent == 2 ↓
1E685C  mov rax,[r8+2A8] ; test rax,rax ; je 1E68A6
1E6868  mov r8,[r8+388]
1E686F  mov ecx,[r9+184]
1E6876  jmp rax                        ; tail-call: cb(id, packet, user)
1E6879  mov rcx,[r8+8] ... jmp [rax+18] ; nEvent == 1 → observer->vtable+0x18(packet)
```

یعنی دو کانال: `nEvent=2` تحویل مستقیم به کاربر، `nEvent=1` تحویل به زنجیرهٔ تبدیل.

### ۲.۴. `StreamConversion::ConvertInputData` — `0x1E69B0`

```asm
1E69B0  ... canary
1E69C9  cmp qword [rcx+590],0 ; je 1E6CA8    ; this->hFormatConvert باید معتبر باشد
1E69DD  test rdx,rdx          ; je 1E6CA8    ; packet != NULL
1E69E6  call 1E53B0 ; test eax,eax ; jne 1E69F9   ; آماده‌بودن قفل/وضعیت
1E69F9  cmp dword [rdi+04],1 ; jne 1E6A20   
1E6A04  cmp dword [rbx+0C],0 ; je  1E6C9E    ; ← مسیر ویژهٔ «نوع ۱» (صوتی)
1E6A11  call 1E5530

1E6A20  mov r9d,[rdi+28]              ; len
1E6A24  mov r8,[rdi+20]               ; src data
1E6A28  mov rcx,[rbx+220]             ; m_pSrcBuf
1E6A2F  mov edx,7E9000                ; 8,257,536 = سقف بافر
1E6A34  call memcpy_s                 ; کپی فریم ورودی به m_pSrcBuf

1E6A39  mov ecx,[rdi+04]              ; nStreamType
1E6A3C  lea eax,[rcx-67] ; cmp eax,1 ; jbe 1E6AEE   ; type ∈ {0x67, 0x68}
1E6A48  cmp ecx,66 ; je 1E6AB9         ; type == 0x66  → MULTI
1E6A4D  cmp ecx,69 ; je 1E6AB9         ; type == 0x69  → MULTI
1E6A52  ... (مسیر RAWDATA) ↓
```

مسیر **RAWDATA** (نوع‌های `0x65`, `0x6A`, …, `0xC9..0xCE`):

```asm
1E6A52  mov rax,[rbx+220]              ; pBuf = m_pSrcBuf
1E6A60  lea r8,[rbx+5B8]               ; ← descriptor (۰x58 بایت)
1E6A67  mov [r8],rax                   ; desc+0x00 = pData
1E6A6A  mov eax,[rdi+28] ; mov [rbx+5C0],eax   ; desc+0x08 = len
1E6A78  mov eax,[rdi+1C] ; mov [rbx+5C4],eax   ; desc+0x0C = packet+0x1C
1E6A85  mov eax,[rdi+00] ; mov [rbx+5C8],eax   ; desc+0x10 = packet+0x00 (tick)
1E6A6D  mov edx,7                      ; ← mode 7
1E6A7B  lea r9d,[rdx+51] = 0x58        ; ← sizeof(descriptor) = 0x58
1E6A8D  call FCInputSourceData
1E6A9C  ... "…FCInputSourceData FC_VIDEO_RAWDATA Failed, StreamType[%d], iRet[0x%x]"
```

مسیر **MULTI** (نوع‌های `0x66`, `0x69`):

```asm
1E6AB9  mov r9d,[rdi+28]               ; len
1E6ABD  mov r8,[rbx+220]               ; pBuf = m_pSrcBuf
1E6AC4  mov rcx,[rbx+590]              ; handle
1E6ACB  xor edx,edx                    ; ← mode 0
1E6ACD  call FCInputSourceData         ; "…FC_MULTI_DATA Failed…"
```

مسیر **DECODED** (نوع‌های `0x67`, `0x68`):

```asm
1E6AEE  cmp ecx,67 ; jne 1E6B0F
1E6AF3  mov r9,[rbx+228] ; mov r8d,[rdi+0C] ; mov edx,[rdi+08]
1E6B01  mov rcx,[rbx+220] ; call 1FA220          ; type 0x67 → مبدل 1
1E6B0F  cmp ecx,68 ; jne 1E6B34
1E6B14  ... call 1FA140                          ; type 0x68 → مبدل 2
1E6B34  ... lea r8,[rbx+598]  ; desc2 (۰x20 بایت) روی m_pYV12Buf
1E6B4F  mov edx,9             ; ← mode 9
1E6B5C  lea r9d,[rdx+17] = 0x20
1E6B66  call FCInputSourceData                   ; "…FC_VIDEO_DECODEDDATA…"
1E6C50  call FCInputSourceData                   ; "…FC_AUDIO_DECODEDDATA…"
```

**نتیجه‌گیری کلیدی:** تبدیل واقعی پیکسل **در این DLL انجام نمی‌شود**. `FC*`ها
(`FCLoadLib`, `FCCreateHandle`, `FCInputSourceData`) توابع یک DLL خارجی‌اند:

```asm
1E6FFF  call FCLoadLib
1E6F99  mov ecx,7E9000 ; call operator new     ; m_pSrcBuf  (+0x220)
1E6FDC  mov ecx,7E9000 ; call operator new     ; m_pYV12Buf (+0x228)
1E702B  call FCCreateHandle → [rbx+590]
```

و نام فایل در رشته‌های دامپ موجود است:
`"FormatConversion\\FormatConversion.dll"`، همچنین `"SystemTransform.dll"`،
`"Algorithm\\AnalysisLayer.dll"`، `"PlayCtrl\\PlayCtrl.dll"`.

---

## ۳. انواع Stream: `0x65..0x69`, `0xC9..0xCE` و نوع `1`

### ۳.۱. فیلتر عمومی API — `USB_StartStreamCallback` @ `0x1F56C0`

```asm
1F5718  mov  ecx,[rbx+04]          ; pParam->dwStreamType
1F571B  lea  eax,[rcx-C9]
1F5721  cmp  eax,5 ; jbe 1F576D    ; ✅ 0xC9 .. 0xCE مجاز
1F5726  lea  eax,[rcx-65]
1F5729  cmp  eax,4 ; jbe 1F576D    ; ✅ 0x65 .. 0x69 مجاز
1F572E  cmp  ecx,1 ; je  1F576D    ; ✅ نوع 1 مجاز
1F5737  "USB_StartStreamCallback(),Parameter error, dwStreamType[%d]"  → -1
```

🔎 **دقیقاً همان مجموعه‌ای که شما حدس زده بودید، با آدرس.** سه خانواده:

| خانواده | اعضا | ماهیت (اثبات‌شده در ادامه) |
|---|---|---|
| `0x65..0x69` | 5 نوع | استریم‌های ویدئویی/دادهٔ دستگاه |
| `0xC9..0xCE` | 6 نوع | آینهٔ خانوادهٔ اول با نگاشت فرمت یکسان |
| `1` | — | **صوتی (audio)** |

اثبات اینکه `1` = صوتی:

```asm
; StreamObserver::Update  @ 0x1E82A3
1E82A3  cmp dword [rbx+04],1
1E82A7  jne 1E82CB                  ; ≠1 → صف ویدئو
1E82A9  lea rsi,[rdi+5E8]           ; صف صوتی
1E82BC  "StreamObserver::Update, audio queue out"
1E82CB  lea rsi,[rdi+3F8]           ; صف ویدئو
1E82DE  "StreamObserver::Update, video queue out"
```

### ۳.۲. جدول نگاشت نوع → فرمت UVC — `InitGetStream` @ `0x1B0529`

```asm
1B0529  lea  eax,[rdx-65]                 ; rdx = dwVideoFormat (نوع)
1B052C  cmp  eax,67h
1B052F  ja   1B0703                       ; خارج از بازه → خطا
1B0535  lea  r8,[0x7FFDBB0C0000]          ; base جدول (RVA 0xC0000)
1B053C  movzx eax,byte [r8+rax+0F0788]    ; جدول بایت (۱۰۴ ورودی) @ 0x7FFDBB1B0788
1B0545  mov  ecx,dword [r8+rax*4+0F0774]  ; جدول آفست (۵ ورودی) @ 0x7FFDBB1B0774
1B054D  add  rcx,r8
1B0550  jmp  rcx                          ; switch
1B0552  mov  edi,7    ; 0x65 → 7      (target 0x1B0552)
1B0560  mov  edi,8    ; 0x66 → 8      (target 0x1B0560)
1B0559  mov  edi,3    ; 0x67 → 3      (target 0x1B0559)
1B0567  mov  edi,11h  ; 0x68 → 0x11   (target 0x1B0567)
1B0703  default: "CUsbDriverLibuvc::InitGetStream, dwVideoFormat[%d] dwWidth[%d] dwHe…" → خطا (0x54)
```

جدول‌ها را از ستون بایت‌های همان دامپ بازسازی کردم (این دو جدول **داخل .text** هستند):

```
byte table @ RVA 0x1B0788 (104 ورودی، به‌ازای نوع 0x65+i):
 [0,1,2,3, 4×100 …]  و در انتها  [1,0,2,3]

offset table @ RVA 0x1B0774:
 idx0=0xF0552  idx1=0xF0560  idx2=0xF0559  idx3=0xF0567  idx4=0xF0703(default)
```

### ۳.۳. جدول نهایی

| نوع (hex) | اندیس جدول | مقصد | `edi` = فرمت UVC |
|---|---|---|---|
| `0x65` | 0 | `0x1B0552` | **7** |
| `0x66` | 1 | `0x1B0560` | **8** |
| `0x67` | 2 | `0x1B0559` | **3** |
| `0x68` | 3 | `0x1B0567` | **0x11** |
| `0x69` | 4 | `0x1B0703` | ❌ پشتیبانی نمی‌شود (خطای 0x54) |
| `0x6A..0xC8` | 4 | `0x1B0703` | ❌ |
| `0xC9` | `0x64`=100 | `0x1B0560` | **8** |
| `0xCA` | 101 | `0x1B0552` | **7** |
| `0xCB` | 102 | `0x1B0559` | **3** |
| `0xCC` | 103 | `0x1B0567` | **0x11** |
| `0xCD`, `0xCE` | >103 → `0x1B052F` | `0x1B0703` | ❌ در این درایور |

نکتهٔ مهم: `0xC9..0xCC` **همان فرمت‌های `0x66, 0x65, 0x67, 0x68`** را می‌گیرند
(با ترتیب جابه‌جا) — یعنی خانوادهٔ دوم نسخهٔ «V2/ACS» همان فرمت‌هاست.
و `0x69 / 0xCD / 0xCE` در مسیر libuvc **باز نمی‌شوند** (ولی در لایهٔ API مجاز شمرده
می‌شوند و در `ConvertInputData` به مسیر MULTI می‌روند — یعنی احتمالاً روی درایور
DirectShow/ACS یا firmware دیگر معنا دارند).

### ۳.۴. تفسیر `edi` (فرمت UVC) — با احتیاط

`edi` به `UvcGetStreamCtrlFormatSize` داده می‌شود:

```asm
1B0583  mov r8d,edi          ; فرمت
1B0586  mov [rsp+20],eax     ; width  (از [rbp-78]=0x140)
1B056F  mov r9d,[rbp-7C]     ; height (0xF0)
1B0577  mov [rsp+28],eax     ; fps    (از [rbp-74]=0x1E)
1B058A  call UvcGetStreamCtrlFormatSize
```

مقادیر `3`, `7`, `8`, `0x11` با شماره‌گذاری استاندارد `uvc_frame_format` چنین می‌شوند:
`3 = UVC_FRAME_FORMAT_RGB` (؟), `7 = GRAY16`, `8 = BY8`, `0x11 = 17`.
⚠️ این تطبیق **فرضیه** است (هدر فرork شدهٔ libuvc در دست نیست و در دامپ enum نیست)؛
آنچه **قطعی** است: چهار مقدار ثابت `{3, 7, 8, 0x11}` به‌ازای چهار نوع، و اینکه
دو نوع از آن‌ها ۱۶-بیتی/بایت‌محور هستند. برای قطعی‌سازی باید enum در
`InterfaceUVC.cpp`/هدر libuvc همین SDK دیده شود.

---

## ۴. ساختار packet و نحوهٔ تحویل

سه جای مستقل دامپ، آفست‌ها را یکسان تأیید می‌کنند: `0x1B0E3E` (سازنده)،
`0x1CDC43` (بازنویسی مدل)، `0x1E69xx` (مصرف‌کننده)، `0x1E8253` (کپی در صف).

| آفست | اندازه | معنا | مدرک |
|---|---|---|---|
| `+0x00` | DWORD | tick/شمارهٔ فریم (`GetTickCount − self[0x58]`) | `1B0E37`/`1B0E3A` |
| `+0x04` | DWORD | **nStreamType** (۰ = تعیین‌نشده؛ ۱ = صوتی) | `1E679C`, `1E82A3` |
| `+0x08` | DWORD | عرض / فیلد فریم | `1B0E3E` ← `pFrame+0x10` |
| `+0x0C` | DWORD | ارتفاع / فیلد فریم | `1B0E45` ← `pFrame+0x14` |
| `+0x10` | DWORD | فیلد اضافی (از مدل) | `1CDC5C` ← `model+0x298` |
| `+0x14..0x1B` | — | صفر | `memset 0xAC` |
| `+0x1C` | DWORD | فیلد فریم (sequence/format) | `1B0E4C` ← `pFrame+0x28` |
| `+0x20` | **QWORD** | **اشاره‌گر داده** | `1B0E5A` ← `pFrame+0x00` |
| `+0x28` | **DWORD** | **طول داده** | `1B0E53` ← `pFrame+0x08` |
| اندازه کل | **0xAC** | ۱۷۲ بایت | `1B0E1F` |

مسیر تحویل کامل:

```
libuvc  ──► CUsbDriverLibuvc::StreamCallback (0x1B0DD0)
            │  می‌سازد: packet{type=0, pData, len, tick, …}
            ▼
        driver->fn(packet, driver->ctx)      ; fn/ctx در 0x1B03F8/0x1B03FC نصب شده
            ▼  (fn = 0x1CDC20)
CUsbDeviceUVC::StreamCallback (0x1CDC20)     ; مدل دستگاه
            │  if (model->[0x28C] != 0 && packet->type != 1):
            │        packet->type = model->[0x28C]      ; 1CDC53
            │        packet->[0x08] = model->[0x290]    ; 1CDC65
            │        packet->[0x0C] = model->[0x294]    ; 1CDC6E
            │        packet->[0x10] = model->[0x298]    ; 1CDC5C
            ▼  tail-jmp
USBStream/صف  (0x1EB8B0),  this = model+0x340
            ▼
StreamCallBack::Update (0x1E6790)            ; tred اختصاصی
   ├─ نوع منطبق  ──────────────► cb(id, packet, user)   ← همان API عمومی
   └─ نوع متفاوت ──────────────► observer->vtable[0x18](packet)
                                     ▼
                        StreamObserver::Update (0x1E8180)
                        کپی ۰x20 بایت هدر + تخصیص [packet+0x28] و کپی داده
                        ▼
                        صف ویدئو (+0x3F8) / صف صوتی (+0x5E8)
                        ▼
                        StreamConversion::ConvertInputData (0x1E69B0)
                        ▼
                        FormatConversion.dll  (mode 0 / 7 / 9)
```

نکتهٔ ریز اما مهم در `0x1CDC43`:

```asm
1CDC43  mov  eax,[rdx+28C]        ; rdx = pThis (مدل)
1CDC4D  cmp  dword [rcx+04],1     ; اگر packet->type == 1 (صوتی) بازنویسی نکن
1CDC53  mov  [rcx+04],eax         ; ← تزریق نوع واقعی استریم در packet
```

پس **همیشه** `packet->nStreamType` را در callback چک کنید؛ مقدار اولیهٔ درایور ۰ است
و مدل آن را با نوع واقعی (مثلاً `0x65`) پر می‌کند.

---

## ۵. سرنخ‌های Raw Data و Thermometry

### ۵.۱. آنچه در این DLL هست

| مورد | آدرس | توضیح |
|---|---|---|
| `FC_VIDEO_RAWDATA` | `0x1E6A7B` (مقدار `0x58`)، پیام خطا @ `0x1E6AA3` | مسیر بافر خام؛ **داده دست‌نخورده** به `FormatConversion.dll` می‌رود |
| `FC_MULTI_DATA` | `0x1E6ACB` (mode 0) | فریم چندگانه/مالتی‌پلکس |
| `FC_VIDEO_DECODEDDATA` | `0x1E6B4F` (mode 9) | فریم دیکد‌شده (۰x20 بایتی descriptor) |
| `StreamTransform::InputRawData` | `0x1EA8xx` ← `SystemTransform.dll` (`SYSTRANS_Input VIDEO_DATA/AUDIO_DATA`) | ترنسفورم بیرونی |
| `USB_THERMOMETRY_*` | `0x0E2xxx` (جدول نام‌ها) | فقط **دستورهای کنترلی** |
| `USB_THERAML_THERMOMETRY_STREAM_ENCODE_PARAM` | `0x0E3330`, `0x0E33AE` | پارامتر **کدگذاری استریم ترمومتری** در دستگاه (نوشتنی) |
| `USB_THERMAL_STREAM_YUV_RESOLUTION` | `0x0E3435`, `0x0E38xx` | رزولوشن استریم YUV — یعنی خروجی می‌تواند YUV با رزولوشن دیگر باشد |
| `USB_ROI_MAX_TEMPERATURE_SEARCH(_RESULT)` | جفت دستور/نتیجه | **نتیجهٔ دما** از دستگاه می‌آید، نه محاسبهٔ محلی |
| `CUsbDeviceVideoBase::GetIRFrame` | `0x1CF7C3`…`0x1CFA52` | خواندن فریم IR از **فایل** با `HPR_FileSeek/HPR_ReadFile` و تطبیق timestamp — نه مسیر زنده |

### ۵.۲. آنچه در این DLL **نیست** (مهم)

* **هیچ تابع تبدیل ۱۶-بیت → سلسیوس پیدا نشد.** در کل ۴۵۶ هزار خط، هیچ
  محاسبهٔ ممیز شناور روی فریم، هیچ LUT دما، و هیچ ثابت پلانک/کالیبراسیون در
  مسیر استریم دیده نمی‌شود. `StreamConversion` فقط:
  1. فریم را در `m_pSrcBuf` کپی می‌کند (`memcpy_s`, سقف `0x7E9000`)،
  2. به `FormatConversion.dll` پاس می‌دهد.
* `CutBandYUV` (رشته در `0x1E5C27`) **تله است**: داخل `FaceDetect.cpp` و
  تابع `AnalyzeCallback` است، نه مسیر ترمومتری.
* دما فقط از دو راه می‌آید: (الف) دستورهای `USB_ROI_MAX_TEMPERATURE_SEARCH*`
  و `USB_THERMOMETRY_BASIC_PARAM` روی کانال کنترل UVC، (ب) پارامترهای
  کالیبراسیون که SDK فقط **منتقل** می‌کند (`USB_THERMOMETRY_CALIBRATION_FILE`,
  `USB_THERMOMETRY_EXPERT_CORRECTION_PARAM`, `USB_TEMPERATURE_CORRECT`).

**پس:** ماتریس دمای پیکسل‌به‌پیکسل باید از **فریم خام ۱۶-بیتی UVC + پارامترهای
کالیبراسیون دستگاه** ساخته شود؛ خودِ `HCUsbSDK.dll` این محاسبه را انجام نمی‌دهد
(یا حداقل در محدودهٔ دامپ‌شده انجام نمی‌دهد). این هم‌خوان با مشاهدهٔ قبلی شماست
که «مدرک قطعی برای استخراج ماتریس رادیومتریک در HCUsbSDK پیدا نشد» — و حالا
دلیلش مشخص است: کار به DLL بیرونی سپرده شده.

---

## ۶. جمع‌بندی: چه چیزی از همین DLL استخراج می‌شود؟

**قابل استخراج (و استخراج شد):**

1. **مجموعهٔ کامل انواع استریم مجاز در API**: `0x65..0x69`, `0xC9..0xCE`, `1`
   (`0x1F5718`) + معنای «۱ = صوتی» (`0x1E82A3`).
2. **نگاشت نوع → فرمت UVC** برای هر ۸ نوع پشتیبانی‌شده، با جدول‌های بایتی
   (`0x1B0774`, `0x1B0788`) و مقادیر `{3, 7, 8, 0x11}`.
3. **ساختار کامل packet** (`0xAC` بایت) و اثبات قطعی `+0x20 = pData`, `+0x28 = len`.
4. **امضای دقیق callback عمومی**: `cb(nChannelId, packet, pUserData)` با آفست‌های
   `this+0x184 / +0x2A8 / +0x388` و قواعد فیلترینگ در `0x1E6790`.
5. **کل زنجیرهٔ فریم** از libuvc تا صف و مبدل، با ۱۲ نقطهٔ کلیدی.
6. **سه حالت تبدیل** (`mode 0/7/9`) و اندازهٔ descriptorها (`0x58`, `0x20`).
7. **این واقعیت که تبدیل واقعی در `FormatConversion.dll` است** — بزرگ‌ترین
   نتیجهٔ عملی این تحلیل.

**قابل استخراج نیست (بدون دامپ بیشتر):**

* معنای قطعی `edi` (enum فرمت UVC) و نام دقیق فیلدهای `uvc_frame`.
* رزولوشن/فرمت واقعی Mini2 V2 (فالبک ۲۴۰×۳۲۰ فقط پیش‌فرض است؛ مقدار واقعی از
  `vtable+0xA0` مدل می‌آید که پیاده‌سازی‌اش `CUsbDeviceUVC`/`CUsbDeviceThermalV2` است).
* لیست Exportهای عمومی (`HC_USBCamera_*`) — جدول Export در دامپ نیست.
* محتوای vtableها و ترتیب اسلات‌ها.

---

## ۷. برای ادامه، دقیقاً چه چیزی باید Disassemble شود

### اولویت ۱ — داخل `HCUsbSDK.dll` (دامپ ناقص است)

| محدوده (RVA) | چرا |
|---|---|
| `0x00000 .. 0x0C0FFF` | Export table + `DllMain` + اولین بلوک کد. نام دقیق APIهای `HC_*` و ورودی‌های واقعی |
| `0x264000 .. انتهای ایمیج` | `.rdata`: رشته‌ها، **vtableها** (`0x289E50` = StreamCallBack، `0x289F88` = StreamConversion، …)، جدول enum دستورها |
| `0x1D3960`, `0x0F1320` | `GetGlobalCtx` و resolver دسترسی (`lUserID → obj`) که سلسلهٔ StartStreamCallback را می‌بندد |
| `0x1E5530`, `0x1FA140`, `0x1FA220` | سه مبدل داخلی که مسیر `0x66/0x67/0x68` صدا می‌زند |
| `0x1BDBA0`, `0x1E7CC0`, `0x1EB8B0` | مدیریت handle، ساخت ترد، ورودی صف USBStream |
| `0x1CD98C ..` (ادامهٔ `SetRawVideoType`) | کجا `model+0x28C/0x290/0x294/0x298` نوشته می‌شوند = **مبدأ نوع/ابعاد واقعی** |

### اولویت ۲ — DLLهای بیرونی (مسیر واقعی پیکسل)

1. **`FormatConversion\FormatConversion.dll`** ← مهم‌ترین.
   نقاط ورود: `FCLoadLib`, `FCCreateHandle`, `FCInputSourceData`,
   `FCOutputData`, `FCSetParam` (نام‌ها از `0x1E6FFF`, `0x1E702B`, `0x1E6A8D`).
   سؤال کلیدی: mode `7` (`FC_VIDEO_RAWDATA`) چه فرمتی می‌خورد و چه می‌دهد؛
   آیا ۱۶-بیت را به YUV/دما نگاشت می‌کند.
2. **`SystemTransform.dll`** — `SYSTRANS_Input(VIDEO_PARA/VIDEO_DATA)`
   (`0x1EA90E`, `0x1EA950`).
3. **`MicroDC_Release_x64.dll`** — طبق یادآوری خودتان، جداگانه؛ احتمال زیادی دارد
   که محاسبهٔ دما/کالیبراسیون و مدل رادیومتریک آنجا باشد (و نه در HCUsbSDK).
4. `Algorithm\AnalysisLayer.dll` فقط اگر مسیر تحلیل خودکار لازم شد.

### آزمون تجربی پیشنهادی (بدون کد، فقط طرح)

`USB_StartStreamCallback` را با `dwStreamType = 0x65` و سپس `0x66`, `0xC9`, `0xCA`
صدا بزنید و در callback، `packet+0x04` (نوع واقعی) و `packet+0x28` (طول) را لاگ کنید.
طول‌های مشاهده‌شده مستقیماً فرمت را لو می‌دهند:
`256×192×2 = 98,304` ⇒ فریم ۱۶-بیتی خام؛ `256×192×3/2 = 73,728` ⇒ YUV420؛
`W×H×2` با ابعاد بزرگ‌تر ⇒ YUY2. این تنها راه قطعی‌کردن فرمت است، چون enum در
دامپ موجود نیست.

---

## پیوست: فهرست آدرس‌های کلیدی

```
0x7FFDBB1B0380  CUsbDriverLibuvc::InitGetStream        (نصب callback، فالبک 0x65/240×320/30)
0x7FFDBB1B0774  جدول آفست switch فرمت (۵ ورودی)
0x7FFDBB1B0788  جدول بایت switch فرمت (۱۰۴ ورودی)
0x7FFDBB1B0DD0  CUsbDriverLibuvc::StreamCallback       (سازندهٔ packet از uvc_frame)
0x7FFDBB1CDC20  CUsbDeviceUVC::StreamCallback          (تزریق نوع واقعی در packet)
0x7FFDBB1CD8E0  CUsbDeviceUVC::SetRawVideoType
0x7FFDBB1CDAF0  CUsbDeviceUVC::StartStream             (vtable+0x70 → InitGetStream)
0x7FFDBB1CDBA0  CUsbDeviceUVC::StopStream
0x7FFDBB1E6710  StreamCallBack::Init                   (memcpy 0x230 → this+0x180 + ترد)
0x7FFDBB1E6790  StreamCallBack::Update                 (مسیریابی + cb(id,packet,user))
0x7FFDBB1E6840  StreamCallBack::FCStreamCallBack       (thread proc، nEvent 1/2)
0x7FFDBB1E68B0  StreamConversion::ctor
0x7FFDBB1E69B0  StreamConversion::ConvertInputData     (memcpy_s + switch نوع)
0x7FFDBB1E6F40  StreamConversion::Init                 (بافر 0x7E9000 + FCLoadLib)
0x7FFDBB1E8180  StreamObserver::Update                 (صف ویدئو/صوت)
0x7FFDBB1F56C0  USB_StartStreamCallback                (اعتبارسنجی نوع استریم)
```
