-- promtlab: Скрипт для "Нарисуй меня!" (Ссылка + ИИ с автопереводом)
local Players = game:GetService("Players")
local VirtualUser = game:GetService("VirtualUser")
local HttpService = game:GetService("HttpService")
local LocalPlayer = Players.LocalPlayer

-- ================= КОНФИГ =================
local USE_TEXT_PROMPT = true  
local CUSTOM_URL = "https://i.imgur.com/example.png" 

-- ВПИШИ СЮДА СВОЙ ЗАПРОС НА РУССКОМ:
local TEXT_PROMPT = "Нубик из роблокса сидит на деревянном стуле" 
local AI_SIZE = 512
-- ==========================================

-- Функция перевода (через бесплатный API Google Translate)
local function translateToEnglish(text)
    local encoded = HttpService:UrlEncode(text)
    local url = "https://translate.googleapis.com/translate_a/single?client=gtx&sl=ru&tl=en&dt=t&q=" .. encoded
    local success, response = pcall(function()
        return HttpService:GetAsync(url)
    end)
    
    if success and response then
        -- Вытаскиваем переведенный текст из JSON-ответа
        local match = string.match(response, '%[%[%["(.-)"')
        if match then return match end
    end
    return text -- Если перевод не удался, возвращаем оригинал
end

-- Функция для получения ссылки от ИИ
local function getAIUrl()
    print("[promtlab] Перевожу запрос на английский...")
    local english_prompt = translateToEnglish(TEXT_PROMPT)
    print("[promtlab] Переведенный промпт: " .. english_prompt)
    
    -- Добавляем стилистические теги для качества
    local final_prompt = english_prompt .. ", masterpiece, best quality, 2d art, clean lines, white background"
    local encoded = HttpService:UrlEncode(final_prompt)
    
    return "https://image.pollinations.ai/prompt/" .. encoded .. "?width=" .. AI_SIZE .. "&height=" .. AI_SIZE .. "&nologo=true&seed=" .. math.random(1, 999999)
end

local function simulateClick(btn)
    local pos = Vector2.new(btn.AbsolutePosition.X + btn.AbsoluteSize.X/2, btn.AbsolutePosition.Y + btn.AbsoluteSize.Y/2)
    VirtualUser:Button1Down(pos)
    VirtualUser:Button1Up(pos)
end

local function findAndDraw(url)
    local gui = LocalPlayer:FindFirstChild("PlayerGui")
    if not gui then return end
    
    local textBox, submitBtn
    
    for _, obj in ipairs(gui:GetDescendants()) do
        if obj:IsA("TextBox") and not textBox then
            local txt = string.lower(obj.Name .. obj.PlaceholderText)
            if string.find(txt, "url") or string.find(txt, "link") or string.find(txt, "name") or string.find(txt, "ссыл") or string.find(txt, "prompt") then
                textBox = obj
            end
        end
        
        if (obj:IsA("TextButton") or obj:IsA("ImageButton")) and not submitBtn then
            local btnText = ""
            if obj:IsA("TextButton") then btnText = obj.Text end
            local lower = string.lower(btnText .. " " .. obj.Name)
            
            if string.find(lower, "submit") or string.find(lower, "upload") or string.find(lower, "draw") or string.find(lower, "load") then
                submitBtn = obj
            end
        end
    end

    if textBox and submitBtn then
        textBox.Text = url
        textBox:SetFocus()
        task.wait(0.5)
        textBox.FocusLost:Fire(true)
        task.wait(0.5)
        simulateClick(submitBtn)
        print("[promtlab] Нажал Submit! Рисуем...")
    else
        warn("[promtlab] Не найдено поле или кнопка. Проверь интерфейс.")
    end
end

-- Запуск
if USE_TEXT_PROMPT then
    print("[promtlab] Генерирую картинку по описанию: " .. TEXT_PROMPT)
    local url = getAIUrl()
    print("[promtlab] Ссылка от ИИ: " .. url)
    findAndDraw(url)
else
    print("[promtlab] Рисую по ссылке...")
    findAndDraw(CUSTOM_URL)
end
