package pl.banshels.noodle;

import com.google.gson.Gson;
import com.google.gson.JsonElement;
import com.google.gson.JsonObject;
import com.google.gson.JsonParser;
import com.google.gson.JsonPrimitive;
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.serializer.legacy.LegacyComponentSerializer;
import org.bukkit.Bukkit;
import org.bukkit.Location;
import org.bukkit.NamespacedKey;
import org.bukkit.OfflinePlayer;
import org.bukkit.World;
import org.bukkit.command.Command;
import org.bukkit.command.CommandExecutor;
import org.bukkit.command.CommandSender;
import org.bukkit.command.PluginCommand;
import org.bukkit.command.TabCompleter;
import org.bukkit.configuration.file.FileConfiguration;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;

import java.io.File;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.util.ArrayList;
import java.util.List;
import java.util.UUID;
import java.util.logging.Level;

public final class BansheNoodle extends JavaPlugin {

    private DatapackInstaller installer;

    @Override
    public void onEnable() {
        installer = new DatapackInstaller(this);

        // Pierwsze uruchomienie: zapisz paczke swiata noodle w world/datapacks.
        if (!installer.isInstalled()) {
            String error = installer.install();
            if (error == null) {
                getLogger().warning("=====================================================");
                getLogger().warning("Zainstalowano paczke swiata noodle.");
                getLogger().warning("ZRESTARTUJ SERWER JESZCZE RAZ, zeby swiat sie zaladowal.");
                getLogger().warning("=====================================================");
            } else {
                getLogger().severe("Nie udalo sie zainstalowac paczki swiata noodle: " + error);
            }
        }

        SpawnStore spawns = new SpawnStore(this);

        PluginCommand command = getCommand("noodle");
        if (command != null) {
            NoodleCommand executor = new NoodleCommand(this, installer, spawns);
            command.setExecutor(executor);
            command.setTabCompleter(executor);
        }
        PluginCommand spawnCommand = getCommand("spawn");
        if (spawnCommand != null) {
            spawnCommand.setExecutor(new SpawnCommand(this));
        }
        getLogger().info("BansheNoodle wlaczony.");
    }
}

/** Kolorowanie tekstu kodami &. */
final class Text {

    private static final LegacyComponentSerializer AMPERSAND = LegacyComponentSerializer.legacyAmpersand();

    private Text() {
    }

    static Component color(String text) {
        return AMPERSAND.deserialize(text);
    }
}

/** Zapisuje paczke danych (data pack) z wymiarem noodle do world/datapacks/banshe_noodle. */
final class DatapackInstaller {

    static final String PACK_FOLDER = "banshe_noodle";
    static final String WORLD_KEY = "noodle:noodle";

    private static final String DIMENSION_JSON = """
            {
              "type": "noodle:overworld",
              "generator": {
                "type": "minecraft:noise",
                "settings": "noodle:overworld",
                "biome_source": {
                  "type": "minecraft:multi_noise",
                  "preset": "minecraft:overworld"
                }
              }
            }
            """;

    private final BansheNoodle plugin;

    DatapackInstaller(BansheNoodle plugin) {
        this.plugin = plugin;
    }

    private File packDir() {
        World main = Bukkit.getWorlds().get(0);
        return new File(new File(main.getWorldFolder(), "datapacks"), PACK_FOLDER);
    }

    boolean isInstalled() {
        return new File(packDir(), "pack.mcmeta").isFile();
    }

    /** Zwraca null, gdy wszystko poszlo dobrze, albo tresc bledu. */
    String install() {
        try {
            // Typ wymiaru bierzemy z wlasnych danych serwera (zawsze zgodny z ta wersja gry),
            // zmieniamy tylko wysokosc swiata na taka jak w paczce noodle.
            JsonObject dimensionType = readVanillaJson("data/minecraft/dimension_type/overworld.json");
            if (dimensionType == null) {
                return "Nie moge odczytac danych wymiaru z serwera (dimension_type/overworld.json).";
            }
            dimensionType.addProperty("min_y", -64);
            dimensionType.addProperty("height", 512);
            dimensionType.addProperty("logical_height", 512);

            byte[] noiseSettings;
            try (InputStream in = plugin.getResource("noodle_noise_settings.json")) {
                if (in == null) {
                    return "Brak pliku noodle_noise_settings.json w pluginie.";
                }
                noiseSettings = in.readAllBytes();
            }

            // pack.mcmeta: formaty bierzemy z wbudowanej paczki serwera.
            JsonObject pack = new JsonObject();
            JsonObject vanillaMeta = readVanillaJson("pack.mcmeta");
            boolean copied = false;
            if (vanillaMeta != null && vanillaMeta.has("pack") && vanillaMeta.get("pack").isJsonObject()) {
                JsonObject vanillaPack = vanillaMeta.getAsJsonObject("pack");
                for (String key : new String[]{"pack_format", "min_format", "max_format", "supported_formats"}) {
                    if (vanillaPack.has(key)) {
                        pack.add(key, vanillaPack.get(key));
                        copied = true;
                    }
                }
            }
            if (!copied) {
                pack.addProperty("pack_format", 94);
            }
            // Od 1.21.9 paczki z formatem > 81 musza miec min_format i max_format.
            JsonElement base = pack.has("pack_format") ? pack.get("pack_format") : null;
            if (!pack.has("min_format")) {
                pack.add("min_format", base != null ? base : new JsonPrimitive(94));
            }
            if (!pack.has("max_format")) {
                pack.add("max_format", pack.get("min_format"));
            }
            pack.addProperty("description", "BansheLS - swiat noodle");
            JsonObject meta = new JsonObject();
            meta.add("pack", pack);

            Gson gson = new Gson();
            File root = packDir();
            write(new File(root, "data/noodle/dimension_type/overworld.json"), gson.toJson(dimensionType).getBytes(StandardCharsets.UTF_8));
            write(new File(root, "data/noodle/worldgen/noise_settings/overworld.json"), noiseSettings);
            write(new File(root, "data/noodle/dimension/noodle.json"), DIMENSION_JSON.getBytes(StandardCharsets.UTF_8));
            // pack.mcmeta na koncu - dopiero on oznacza, ze instalacja sie udala.
            write(new File(root, "pack.mcmeta"), gson.toJson(meta).getBytes(StandardCharsets.UTF_8));
            return null;
        } catch (Exception e) {
            plugin.getLogger().log(Level.SEVERE, "Blad instalacji paczki noodle", e);
            return String.valueOf(e.getMessage());
        }
    }

    private JsonObject readVanillaJson(String path) throws IOException {
        try (InputStream in = Bukkit.class.getClassLoader().getResourceAsStream(path)) {
            if (in == null) {
                return null;
            }
            return JsonParser.parseReader(new InputStreamReader(in, StandardCharsets.UTF_8)).getAsJsonObject();
        }
    }

    private void write(File file, byte[] content) throws IOException {
        file.getParentFile().mkdirs();
        Files.write(file.toPath(), content);
    }
}

/** Zapisuje miejsca spawnu w swiecie noodle w config.yml (globalny i per gracz). */
final class SpawnStore {

    private final BansheNoodle plugin;

    SpawnStore(BansheNoodle plugin) {
        this.plugin = plugin;
    }

    void setGlobal(Location location) {
        write("spawn.global", location);
    }

    void setPlayer(UUID id, Location location) {
        write("spawn.players." + id, location);
    }

    /** Spawn gracza, a jesli go nie ma - spawn globalny. Null, gdy nic nie ustawiono. */
    Location get(UUID id, World world) {
        Location own = read("spawn.players." + id, world);
        return own != null ? own : read("spawn.global", world);
    }

    private void write(String path, Location location) {
        FileConfiguration config = plugin.getConfig();
        config.set(path + ".x", location.getX());
        config.set(path + ".y", location.getY());
        config.set(path + ".z", location.getZ());
        config.set(path + ".yaw", (double) location.getYaw());
        config.set(path + ".pitch", (double) location.getPitch());
        plugin.saveConfig();
    }

    private Location read(String path, World world) {
        FileConfiguration config = plugin.getConfig();
        if (!config.isConfigurationSection(path)) {
            return null;
        }
        return new Location(
                world,
                config.getDouble(path + ".x"),
                config.getDouble(path + ".y"),
                config.getDouble(path + ".z"),
                (float) config.getDouble(path + ".yaw"),
                (float) config.getDouble(path + ".pitch"));
    }
}

/** /spawn - (OP) teleport na overworld na 0 90 0. */
final class SpawnCommand implements CommandExecutor {

    private final BansheNoodle plugin;

    SpawnCommand(BansheNoodle plugin) {
        this.plugin = plugin;
    }

    @Override
    public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
        if (!(sender instanceof Player player)) {
            sender.sendMessage(Text.color("&cTa komenda jest dostepna tylko dla graczy."));
            return true;
        }
        if (!player.hasPermission("banshels.noodle.admin")) {
            player.sendMessage(Text.color("&cNie masz uprawnien do tej komendy."));
            return true;
        }
        World overworld = Bukkit.getWorlds().get(0);
        Location target = new Location(overworld, 0.5, 90, 0.5);
        player.teleportAsync(target).thenAccept(success -> {
            if (success) {
                player.sendMessage(Text.color("&aTeleportowano na overworld (0 90 0)."));
            }
        });
        return true;
    }
}

/**
 * /noodle                     - teleport siebie na swiat noodle
 * /noodle (nick)              - (OP) teleport gracza na swiat noodle
 * /noodle spawn               - (OP) ustawia globalny spawn w noodle tam, gdzie stoisz
 * /noodle setspawn (nick)     - (OP) ustawia spawn w noodle dla gracza tam, gdzie stoisz
 * /noodle install             - (OP) ponowny zapis paczki
 */
final class NoodleCommand implements CommandExecutor, TabCompleter {

    private static final String NO_PERMISSION = "&cNie masz uprawnien do tej komendy.";

    private final BansheNoodle plugin;
    private final DatapackInstaller installer;
    private final SpawnStore spawns;

    NoodleCommand(BansheNoodle plugin, DatapackInstaller installer, SpawnStore spawns) {
        this.plugin = plugin;
        this.installer = installer;
        this.spawns = spawns;
    }

    @Override
    public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
        if (args.length >= 1) {
            if (!sender.hasPermission("banshels.noodle.admin")) {
                sender.sendMessage(Text.color(NO_PERMISSION));
                return true;
            }
            switch (args[0].toLowerCase()) {
                case "install" -> install(sender);
                case "spawn" -> setGlobalSpawn(sender);
                case "setspawn" -> setPlayerSpawn(sender, args);
                default -> teleportOther(sender, args[0]);
            }
            return true;
        }

        if (!(sender instanceof Player player)) {
            sender.sendMessage(Text.color("&cTa komenda jest dostepna tylko dla graczy."));
            return true;
        }
        if (!player.hasPermission("banshels.noodle")) {
            player.sendMessage(Text.color(NO_PERMISSION));
            return true;
        }
        sendToNoodle(player, player);
        return true;
    }

    private void install(CommandSender sender) {
        String error = installer.install();
        if (error != null) {
            sender.sendMessage(Text.color("&cBlad instalacji: " + error));
        } else {
            sender.sendMessage(Text.color("&aPaczka swiata noodle zostala zapisana. &7Zrestartuj serwer, zeby swiat sie zaladowal."));
        }
    }

    private void teleportOther(CommandSender sender, String name) {
        Player target = Bukkit.getPlayerExact(name);
        if (target == null) {
            sender.sendMessage(Text.color("&cGracz &f" + name + " &cnie jest online."));
            return;
        }
        sendToNoodle(target, sender);
        if (!target.equals(sender)) {
            sender.sendMessage(Text.color("&aTeleportuje &f" + target.getName() + " &ana swiat noodle."));
        }
    }

    private void setGlobalSpawn(CommandSender sender) {
        Player player = noodlePlayer(sender);
        if (player == null) {
            return;
        }
        spawns.setGlobal(player.getLocation());
        sender.sendMessage(Text.color("&aUstawiono spawn w noodle dla wszystkich teleportowanych graczy."));
    }

    private void setPlayerSpawn(CommandSender sender, String[] args) {
        if (args.length < 2) {
            sender.sendMessage(Text.color("&cUzycie: /noodle setspawn (nick gracza)"));
            return;
        }
        Player admin = noodlePlayer(sender);
        if (admin == null) {
            return;
        }
        Player online = Bukkit.getPlayerExact(args[1]);
        OfflinePlayer target = online != null ? online : Bukkit.getOfflinePlayerIfCached(args[1]);
        if (target == null) {
            sender.sendMessage(Text.color("&cNie znam gracza &f" + args[1] + "&c."));
            return;
        }
        spawns.setPlayer(target.getUniqueId(), admin.getLocation());
        String shown = target.getName() != null ? target.getName() : args[1];
        sender.sendMessage(Text.color("&aUstawiono w tym miejscu spawn w noodle dla gracza &f" + shown + "&a."));
    }

    /** Zwraca gracza, jesli sender jest graczem stojacym w swiecie noodle; inaczej pisze blad i zwraca null. */
    private Player noodlePlayer(CommandSender sender) {
        if (!(sender instanceof Player player)) {
            sender.sendMessage(Text.color("&cTa komenda jest dostepna tylko dla graczy."));
            return null;
        }
        World world = findWorld();
        if (world == null) {
            sender.sendMessage(Text.color("&cSwiat noodle nie jest jeszcze zaladowany. Administrator musi zrestartowac serwer."));
            return null;
        }
        if (!player.getWorld().equals(world)) {
            sender.sendMessage(Text.color("&cMusisz stac na swiecie noodle."));
            return null;
        }
        return player;
    }

    /** Teleportuje gracza do jego spawnu w noodle (osobisty, potem globalny, potem 0,0). */
    private void sendToNoodle(Player target, CommandSender requester) {
        World world = findWorld();
        if (world == null) {
            requester.sendMessage(Text.color("&cSwiat noodle nie jest jeszcze zaladowany. Administrator musi zrestartowac serwer."));
            return;
        }

        Location saved = spawns.get(target.getUniqueId(), world);
        if (saved != null) {
            teleport(target, saved);
            return;
        }

        final int x = 0;
        final int z = 0;
        world.getChunkAtAsync(x >> 4, z >> 4).thenAccept(chunk ->
                Bukkit.getScheduler().runTask(plugin, () -> {
                    if (!target.isOnline()) {
                        return;
                    }
                    int y = world.getHighestBlockYAt(x, z);
                    teleport(target, new Location(world, x + 0.5, y + 1, z + 0.5));
                }));
    }

    private void teleport(Player player, Location location) {
        player.teleportAsync(location).thenAccept(success -> {
            if (success) {
                player.sendMessage(Text.color("&aTeleportowano na swiat noodle!"));
            }
        });
    }

    private World findWorld() {
        NamespacedKey key = NamespacedKey.fromString(DatapackInstaller.WORLD_KEY);
        if (key != null) {
            World byKey = Bukkit.getWorld(key);
            if (byKey != null) {
                return byKey;
            }
        }
        for (World world : Bukkit.getWorlds()) {
            if (world.getName().toLowerCase().contains("noodle")) {
                return world;
            }
        }
        return null;
    }

    @Override
    public List<String> onTabComplete(CommandSender sender, Command command, String alias, String[] args) {
        List<String> result = new ArrayList<>();
        if (!sender.hasPermission("banshels.noodle.admin")) {
            return result;
        }
        if (args.length == 1) {
            String prefix = args[0].toLowerCase();
            for (String option : new String[]{"install", "spawn", "setspawn"}) {
                if (option.startsWith(prefix)) {
                    result.add(option);
                }
            }
            addPlayers(result, prefix);
        } else if (args.length == 2 && args[0].equalsIgnoreCase("setspawn")) {
            addPlayers(result, args[1].toLowerCase());
        }
        return result;
    }

    private void addPlayers(List<String> result, String prefix) {
        for (Player online : Bukkit.getOnlinePlayers()) {
            if (online.getName().toLowerCase().startsWith(prefix)) {
                result.add(online.getName());
            }
        }
    }
}
