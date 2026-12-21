# AgentPolicyPack

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <strong>العربية</strong>
</p>

<div dir="rtl">

**قواعد حوكمة لوكلاء الذكاء الاصطناعي قابلة للنقل وحتمية وبرفض افتراضي (fail-closed).**

> هذا المستند ملخص مترجم لملف [README](README.md) الإنجليزي، والنسخة الإنجليزية هي المرجع عند أي اختلاف. آخر مزامنة: 2026-12-21. نرحب بتحسينات المتحدثين الأصليين.

إصدار تجريبي (Beta) · Apache-2.0 · Python 3.11–3.13 · أحدث إصدار: [![agentpolicypack](https://img.shields.io/pypi/v/agentpolicypack.svg?label=agentpolicypack)](https://pypi.org/project/agentpolicypack/)

## نظرة عامة

يتيح AgentPolicyPack تعريف قواعد حوكمة وكلاء الذكاء الاصطناعي مرة واحدة، ثم اختبارها ونقلها بين النماذج والأطر والمزوّدين وبيئات النشر. يوفّر تنسيق حزم سياسات محايدًا تجاه المزوّدين، ومقيِّمًا برفض افتراضي، واختبارات للسياسات، ومحاكاة، ومقارنة، وواجهة Python، وواجهة أوامر (`agentpolicy`). يُرجع القرارات فقط، وتطبيقها مسؤولية أنظمة خارجية.

هذا المشروع جزء من منظومة [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) ويمكن استخدامه وحده. Linux of AI مشروع مستقل مفتوح المصدر، وليس تابعًا لمؤسسة Linux Foundation ولا معتمدًا أو مدعومًا منها.

## الميزات

- حزم سياسات بصيغتي YAML وJSON تُحمَّل بمحللات آمنة، ترفض الحقول غير المعروفة ولا تقبل مراسي YAML أو أسماءها المستعارة أو وسومها الصريحة
- مطابقة حسب الفاعل والإجراء والمورد والأداة والنموذج والمزوّد والبيئة، بلغة شروط منظَّمة ذات تداخل محدود
- استراتيجيات حل التعارض: `deny_overrides` (الافتراضية) و`allow_overrides` و`first_applicable` و`highest_priority` و`only_one_applicable`
- التأثيرات: `allow` و`deny` و`require_review` و`limit` و`redact` و`log_only`، مع الالتزامات وتجميع الحد الأكثر تقييدًا، وتكاليف بدقة `Decimal`
- تطبيع حتمي، وبصمات، ومعرّفات قرارات، وتقارير
- اختبارات سياسات مدمجة وتغطيتها، ومحاكاة دفعية غير متصلة، ومقارنة حزمتين، وتصنيف متحفظ للتغييرات (تخفيف، تشديد، احتمال كسر، معلوماتي)

## التثبيت

</div>

```bash
python -m pip install agentpolicypack
```

<div dir="rtl">

## بدء سريع

</div>

```bash
agentpolicy evaluate examples/tool_governance/policy.yaml --request examples/tool_governance/allow-search-request.yaml
agentpolicy test examples/tool_governance/policy.yaml
agentpolicy coverage examples/tool_governance/policy.yaml
```

<div dir="rtl">

## القيود والحدود

- يجب أن تطبّق أنظمة خارجية القرارات؛ على المستدعي أن يعتمد على `Decision.effective_decision` أو `Decision.allowed`.
- لا يتضمن تكاملًا مع مزوّدي الهوية، ولا إدارة للأسرار، ولا جدار حماية للشبكة، ولا عزلًا على مستوى نظام التشغيل.
- السياسات لا تضمن سلوك النموذج، وليست شهادة قانونية أو تنظيمية.
- الالتزامات المخصّصة تُحفظ لكنها لا تُنفَّذ.
- تصنيف التغييرات متحفظ وقائم على قواعد، وتغطية اختبارات السياسات ليست تغطية للشيفرة.
- قد يتغير تنسيق الحزم قبل 1.0.

## الأمان

لم يُنشر أي تنبيه أمني حتى الآن.

للإبلاغ عن ثغرة، استخدم **Report a vulnerability** في تبويب Security (الإبلاغ الخاص عن الثغرات في GitHub)، ولا تفتح issue علنيًا. راجع [SECURITY.md](SECURITY.md).

## التوثيق الكامل (بالإنجليزية)

تجد الأوامر والإعدادات وواجهة البرمجة والقائمة الكاملة للقيود في ملف [README](README.md) الإنجليزي.

## الترخيص

يُوزَّع المشروع بموجب [Apache License 2.0](LICENSE).

</div>
