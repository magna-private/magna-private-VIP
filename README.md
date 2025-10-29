-- =========================
-- 📌 PESTAÑA AUTO FARM
-- =========================
local main = window:AddTab("Farm")

local megaFastRebirth = false
local omegaFarmLegends = false
local autoEatEnabled = false

main:AddLabel("━━━━━━ Farmeo para PACKS ━━━━━━")
main:AddSwitch("Mega Fast FARM / No LAG", function(state)
    megaFastRebirth = state
    if not state then
        getgenv()._AutoRepFarmEnabled = false
        warn("[Auto Rep Farm] DESACTIVADO")
        return
    end

    task.spawn(function()
        local ReplicatedStorage = game:GetService("ReplicatedStorage")

        local PET_NAME = "Swift Samurai"
        local ROCK_NAME = "Rock5M"
        local PROTEIN_EGG_NAME = "ProteinEgg"
        local PROTEIN_EGG_INTERVAL = 30 * 60
        local REPS_PER_CYCLE = 8
        local REP_DELAY = 0.001
        local ROCK_INTERVAL = 5

        getgenv()._AutoRepFarmEnabled = true
        warn("[Auto Rep Farm] ACTIVADO (OPTIMIZADO)")

        local HumanoidRootPart
        local lastProteinEggTime = 0
        local lastRockTime = 0

        local function updateCharacterRefs()
            local character = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
            HumanoidRootPart = character:WaitForChild("HumanoidRootPart", 5)
        end

        local function equipPet()
            local petsFolder = LocalPlayer:FindFirstChild("petsFolder")
            if petsFolder and petsFolder:FindFirstChild("Unique") then
                for _, pet in pairs(petsFolder.Unique:GetChildren()) do
                    if pet.Name == PET_NAME then
                        ReplicatedStorage.rEvents.equipPetEvent:FireServer("equipPet", pet)
                        break
                    end
                end
            end
        end

        local function eatProteinEgg()
            local backpack = LocalPlayer:FindFirstChild("Backpack")
            if backpack then
                for _, item in pairs(backpack:GetChildren()) do
                    if item.Name == PROTEIN_EGG_NAME then
                        ReplicatedStorage.rEvents.eatEvent:FireServer("eat", item)
                        break
                    end
                end
            end
        end

        local function hitRock()
            local rock = workspace:FindFirstChild(ROCK_NAME)
            if rock and HumanoidRootPart then
                HumanoidRootPart.CFrame = rock.CFrame * CFrame.new(0, 0, -5)
                ReplicatedStorage.rEvents.hitEvent:FireServer("hit", rock)
            end
        end

        updateCharacterRefs()
        equipPet()
        lastProteinEggTime = tick()

        while getgenv()._AutoRepFarmEnabled do
            if LocalPlayer:FindFirstChild("muscleEvent") then
                for i = 1, REPS_PER_CYCLE do
                    LocalPlayer.muscleEvent:FireServer("rep")
                end
            end

            if tick() - lastProteinEggTime >= PROTEIN_EGG_INTERVAL then
                eatProteinEgg()
                lastProteinEggTime = tick()
            end

            if tick() - lastRockTime >= ROCK_INTERVAL then
                hitRock()
                lastRockTime = tick()
            end

            task.wait(REP_DELAY)
        end
    end)
end)

-- =====================================
-- 🔹 Mega Fast REBIRTH / 1 SEG
-- =====================================
main:AddSwitch("Mega Fast REBIRTH / 1 SEG", function(state)
    omegaFarmLegends = state
    if not state then return end

    task.spawn(function()
        local ReplicatedStorage = game:GetService("ReplicatedStorage")
        local globalFunctions = require(ReplicatedStorage:WaitForChild("globalFunctions"))

        local leaderstats = LocalPlayer:WaitForChild("leaderstats")
        local Strength = leaderstats:WaitForChild("Strength")
        local Rebirths = leaderstats:WaitForChild("Rebirths")

        local rebirthRemote = ReplicatedStorage.rEvents.rebirthRemote
        local equipPetEvent = ReplicatedStorage.rEvents.equipPetEvent

        local function unequipAllPets()
            local f = LocalPlayer:WaitForChild("petsFolder")
            for _, h in pairs(f:GetChildren()) do
                if h:IsA("Folder") then
                    for _, j in pairs(h:GetChildren()) do
                        equipPetEvent:FireServer("unequipPet", j)
                    end
                end
            end
        end

        local function equipPet(petName)
            unequipAllPets()
            task.wait(0.05)
            for _, n in pairs(LocalPlayer.petsFolder.Unique:GetChildren()) do
                if n.Name == petName then
                    equipPetEvent:FireServer("equipPet", n)
                end
            end
        end

        while true do
            local neededStrength = globalFunctions.calculateRequiredRebirthStrength(Rebirths.Value, LocalPlayer)
            equipPet("Swift Samurai")

            while Strength.Value < neededStrength do
                for i = 1, 10 do
                    LocalPlayer.muscleEvent:FireServer("rep")
                end
                task.wait()
            end

            equipPet("Tribal Overlord")
            local oldRebirths = Rebirths.Value

            repeat
                rebirthRemote:InvokeServer("rebirthRequest")
                task.wait()
            until Rebirths.Value > oldRebirths

            task.wait(1)
        end
    end)
end)
