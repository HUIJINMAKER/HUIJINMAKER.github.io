<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>宠物属性计算器</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdn.jsdelivr.net/npm/font-awesome@4.7.0/css/font-awesome.min.css" rel="stylesheet">
    <script>
        // 配置Tailwind自定义样式
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#4F46E5',
                        secondary: '#10B981',
                        accent: '#F59E0B',
                        dark: '#1F2937',
                        light: '#F3F4F6'
                    },
                    fontFamily: {
                        sans: ['Inter', 'system-ui', 'sans-serif'],
                    },
                }
            }
        }
    </script>
    <style type="text/tailwindcss">
        @layer utilities {
            .input-focus {
                @apply focus:ring-2 focus:ring-primary/50 focus:border-primary focus:outline-none;
            }
            .card-shadow {
                @apply shadow-lg shadow-primary/10 hover:shadow-primary/20 transition-shadow duration-300;
            }
            .btn-hover {
                @apply hover:scale-105 transition-transform duration-200 hover:shadow-md;
            }
        }
    </style>
</head>
<body class="bg-gradient-to-br from-light to-gray-200 min-h-screen font-sans text-dark">
    <div class="container mx-auto px-4 py-8 max-w-4xl">
        <!-- 标题区域 -->
        <header class="text-center mb-8">
            <h1 class="text-[clamp(1.8rem,4vw,2.5rem)] font-bold text-primary mb-2">宠物属性计算器</h1>
            <p class="text-gray-600">精准计算宠物最终属性值，支持多种参数配置</p>
        </header>

        <!-- 计算器卡片 -->
        <div class="bg-white rounded-2xl p-6 md:p-8 card-shadow mb-8">
            <form id="petForm" class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <!-- 第一列输入项 -->
                <div class="space-y-5">
                    <!-- 成长大小 -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1" for="growthSize">
                            <i class="fa fa-line-chart mr-1 text-primary"></i>成长大小 (b)
                        </label>
                        <input type="number" id="growthSize" step="0.1" 
                               class="w-full px-4 py-2 border rounded-lg input-focus"
                               placeholder="输入成长大小数值">
                    </div>

                    <!-- 种族值 -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1" for="raceValue">
                            <i class="fa fa-star mr-1 text-primary"></i>种族值 (a)
                        </label>
                        <input type="number" id="raceValue" 
                               class="w-full px-4 py-2 border rounded-lg input-focus"
                               placeholder="输入种族值数值">
                    </div>

                    <!-- 宠物等级 -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1" for="petLevel">
                            <i class="fa fa-level-up mr-1 text-primary"></i>宠物等级 (c)
                        </label>
                        <input type="number" id="petLevel" min="1" 
                               class="w-full px-4 py-2 border rounded-lg input-focus"
                               placeholder="输入宠物等级数值">
                    </div>

                    <!-- 宠物星级 -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1" for="petStar">
                            <i class="fa fa-diamond mr-1 text-primary"></i>宠物星级 (d)
                        </label>
                        <input type="number" id="petStar" min="0" 
                               class="w-full px-4 py-2 border rounded-lg input-focus"
                               placeholder="输入宠物星级数值">
                    </div>

                    <!-- 天赋加成 -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1" for="talentBonus">
                            <i class="fa fa-gift mr-1 text-primary"></i>天赋加成 (e)
                        </label>
                        <input type="number" id="talentBonus" step="0.01" min="0" 
                               class="w-full px-4 py-2 border rounded-lg input-focus"
                               placeholder="输入天赋加成倍数(如1.2)">
                    </div>
                </div>

                <!-- 第二列输入项 -->
                <div class="space-y-5">
                    <!-- 属性类型 -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">
                            <i class="fa fa-tags mr-1 text-primary"></i>属性类型
                        </label>
                        <select id="attrType" 
                                class="w-full px-4 py-2 border rounded-lg input-focus">
                            <option value="life">生命 (x=20, y=1)</option>
                            <option value="energy">能量 (x=50, y=0.5)</option>
                            <option value="other">其他 (x=8, y=0.5)</option>
                        </select>
                    </div>

                    <!-- 突破名前缀 -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">
                            <i class="fa fa-bolt mr-1 text-primary"></i>突破名前缀
                        </label>
                        <select id="breakPrefix" 
                                class="w-full px-4 py-2 border rounded-lg input-focus">
                            <option value="无">无 (p=0, q=1)</option>
                            <option value="真">真 (p=5, q=2)</option>
                            <option value="梦">梦 (p=20, q=3)</option>
                            <option value="超">超 (p=39, q=4)</option>
                            <option value="圣">圣 (p=64, q=5)</option>
                            <option value="幻">幻 (p=95, q=6)</option>
                            <option value="极">极 (p=132, q=7)</option>
                            <option value="神">神 (p=175, q=8)</option>
                            <option value="远古">远古 (p=250, q=0)</option>
                        </select>
                    </div>

                    <!-- 突破名后缀 -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1" for="breakSuffix">
                            <i class="fa fa-plus-circle mr-1 text-primary"></i>突破名后缀 (o)
                        </label>
                        <input type="number" id="breakSuffix" min="0" 
                               class="w-full px-4 py-2 border rounded-lg input-focus"
                               placeholder="输入突破名后缀数值">
                    </div>

                    <!-- 训练值 -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1" for="trainingValue">
                            <i class="fa fa-dumbbell mr-1 text-primary"></i>训练值 (m)
                        </label>
                        <input type="number" id="trainingValue" min="0" 
                               class="w-full px-4 py-2 border rounded-lg input-focus"
                               placeholder="输入训练值数值">
                    </div>

                    <!-- 性格加成 -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1" for="personalityBonus">
                            <i class="fa fa-heart mr-1 text-primary"></i>性格加成 (n)
                        </label>
                        <input type="number" id="personalityBonus" step="0.01" min="0" 
                               class="w-full px-4 py-2 border rounded-lg input-focus"
                               placeholder="输入性格加成倍数(如1.1)">
                    </div>
                </div>

                <!-- 计算按钮 -->
                <div class="md:col-span-2 flex justify-center mt-4">
                    <button type="button" id="calculateBtn"
                            class="bg-primary text-white px-8 py-3 rounded-lg font-medium btn-hover
                                   flex items-center gap-2">
                        <i class="fa fa-calculator"></i> 计算最终属性
                    </button>
                </div>
            </form>
        </div>

        <!-- 结果展示区域 -->
        <div id="resultArea" class="bg-white rounded-2xl p-6 md:p-8 card-shadow hidden">
            <h2 class="text-xl font-semibold text-primary mb-4 flex items-center">
                <i class="fa fa-check-circle mr-2"></i>计算结果
            </h2>
            <div class="flex flex-col items-center justify-center py-4">
                <div class="text-[clamp(1.5rem,3vw,2rem)] font-bold text-dark mb-2" id="finalResult">
                    0
                </div>
                <p class="text-gray-600">宠物最终属性值 (保留2位小数)</p>
                
                <!-- 计算过程展开 -->
                <div class="mt-6 w-full">
                    <button id="showProcessBtn" class="text-primary hover:text-primary/80 flex items-center gap-1">
                        <i class="fa fa-chevron-down"></i> 查看计算过程
                    </button>
                    <div id="calcProcess" class="mt-4 p-4 bg-light rounded-lg hidden text-sm">
                        <pre id="processText" class="whitespace-pre-wrap text-gray-700"></pre>
                    </div>
                </div>
            </div>
        </div>

        <!-- 页脚 -->
        <footer class="mt-12 text-center text-gray-500 text-sm">
            <p>宠物属性计算器 © 2025 | 计算公式：最终属性=(((a+0.3b)*(300+3b)*c/25000+c*y+d-2+x)*n+m+p+o*q)*e</p>
        </footer>
    </div>

    <script>
        // 前缀对应的p和q值映射
        const prefixMap = {
            '无': { p: 0, q: 1 },
            '真': { p: 5, q: 2 },
            '梦': { p: 20, q: 3 },
            '超': { p: 39, q: 4 },
            '圣': { p: 64, q: 5 },
            '幻': { p: 95, q: 6 },
            '极': { p: 132, q: 7 },
            '神': { p: 175, q: 8 },
            '远古': { p: 250, q: 0 }
        };

        // 属性类型对应的x和y值映射
        const attrMap = {
            'life': { x: 20, y: 1 },
            'energy': { x: 50, y: 0.5 },
            'other': { x: 8, y: 0.5 }
        };

        // 获取DOM元素
        const petForm = document.getElementById('petForm');
        const calculateBtn = document.getElementById('calculateBtn');
        const resultArea = document.getElementById('resultArea');
        const finalResult = document.getElementById('finalResult');
        const showProcessBtn = document.getElementById('showProcessBtn');
        const calcProcess = document.getElementById('calcProcess');
        const processText = document.getElementById('processText');

        // 计算函数
        function calculatePetAttr() {
            // 获取输入值
            const b = parseFloat(document.getElementById('growthSize').value) || 0;
            const a = parseFloat(document.getElementById('raceValue').value) || 0;
            const c = parseFloat(document.getElementById('petLevel').value) || 0;
            const d = parseFloat(document.getElementById('petStar').value) || 0;
            const e = parseFloat(document.getElementById('talentBonus').value) || 0;
            const o = parseFloat(document.getElementById('breakSuffix').value) || 0;
            const m = parseFloat(document.getElementById('trainingValue').value) || 0;
            const n = parseFloat(document.getElementById('personalityBonus').value) || 0;
            
            // 获取属性类型对应的x,y值
            const attrType = document.getElementById('attrType').value;
            const { x, y } = attrMap[attrType];
            
            // 获取突破前缀对应的p,q值
            const prefix = document.getElementById('breakPrefix').value;
            const { p, q } = prefixMap[prefix];

            // 验证必填项
            if ([a, b, c, d, e, n].some(val => isNaN(val) || val === 0)) {
                alert('请填写所有必填数值（成长大小、种族值、等级、星级、天赋加成、性格加成）');
                return;
            }

            // 分步计算
            let step1 = a + 0.3 * b; // (a + 0.3b)
            let step2 = 300 + 3 * b; // (300 + 3b)
            let step3 = step1 * step2; // (a+0.3b)*(300+3b)
            let step4 = step3 * c / 25000; // (a+0.3b)*(300+3b)*c/25000
            let step5 = c * y; // c*y
            let step6 = step4 + step5 + d - 2 + x; // 上一步 + c*y + d -2 +x
            let step7 = step6 * n; // 上一步 * n
            let step8 = step7 + m + p + o * q; // 上一步 + m + p + o*q
            let final = step8 * e; // 最终结果

            // 显示结果
            resultArea.classList.remove('hidden');
            finalResult.textContent = final.toFixed(2);

            // 构建计算过程文本
            const process = `
计算公式：最终属性 = (((a+0.3b)*(300+3b)*c/25000 + c*y + d - 2 + x)*n + m + p + o*q)*e

参数取值：
a(种族值) = ${a}
b(成长大小) = ${b}
c(宠物等级) = ${c}
d(宠物星级) = ${d}
e(天赋加成) = ${e}
x = ${x}, y = ${y} (属性类型：${document.getElementById('attrType').options[document.getElementById('attrType').selectedIndex].text})
p = ${p}, q = ${q} (突破前缀：${prefix})
o(突破后缀) = ${o}
m(训练值) = ${m}
n(性格加成) = ${n}

分步计算：
1. (a + 0.3b) = ${a} + 0.3×${b} = ${step1.toFixed(4)}
2. (300 + 3b) = 300 + 3×${b} = ${step2.toFixed(4)}
3. 步骤1 × 步骤2 = ${step1.toFixed(4)} × ${step2.toFixed(4)} = ${step3.toFixed(4)}
4. 步骤3 × c ÷ 25000 = ${step3.toFixed(4)} × ${c} ÷ 25000 = ${step4.toFixed(4)}
5. c × y = ${c} × ${y} = ${step5.toFixed(4)}
6. 步骤4 + 步骤5 + d - 2 + x = ${step4.toFixed(4)} + ${step5.toFixed(4)} + ${d} - 2 + ${x} = ${step6.toFixed(4)}
7. 步骤6 × n = ${step6.toFixed(4)} × ${n} = ${step7.toFixed(4)}
8. 步骤7 + m + p + o×q = ${step7.toFixed(4)} + ${m} + ${p} + ${o}×${q} = ${step8.toFixed(4)}
9. 步骤8 × e = ${step8.toFixed(4)} × ${e} = ${final.toFixed(4)} ≈ ${final.toFixed(2)}
            `;
            
            processText.textContent = process;
        }

        // 事件监听
        calculateBtn.addEventListener('click', calculatePetAttr);
        
        // 切换计算过程显示
        showProcessBtn.addEventListener('click', () => {
            calcProcess.classList.toggle('hidden');
            const icon = showProcessBtn.querySelector('i');
            icon.classList.toggle('fa-chevron-down');
            icon.classList.toggle('fa-chevron-up');
            showProcessBtn.querySelector('span').textContent = calcProcess.classList.contains('hidden') 
                ? '查看计算过程' 
                : '收起计算过程';
        });

        // 支持回车提交
        petForm.addEventListener('keypress', (e) => {
            if (e.key === 'Enter') {
                e.preventDefault();
                calculatePetAttr();
            }
        });
    </script>
</body>
</html>
