
<p align="center">
    <h3 align="center">Xinux Plymouth Theme</h3>
</p>

<p align="center">
    <img src=".github/assets/xinux.png" alt="Xinux Plymouth">
</p>

Animated plymouth theme with Xinux logo and elegant look.

### Flake Install

Include in your `flake.nix` inputs:

```nix
inputs.mac-style-plymouth = {
  url = "github:xinux-org/xinux-plymouth-theme";
  inputs.nixpkgs.follows = "nixpkgs";
};
```

Apply the overlay (`mac-style-plymouth.overlays.default`) to nixpkgs, and enable plymouth as follows.

```nix
# in example
pkgs = import nixpkgs {
  overlays = [ inputs.mac-style-plymouth.overlays.default ];
};
```

Use Theme 🥳

```nix
boot = {
  plymouth = {
    enable = true;
    theme = "mac-style";
    themePackages = [ pkgs.mac-style-plymouth ];
  };
};
```

## Legacy Install

Configurate plymouth

```nix
{ pkgs, ... }: let
    mac-style-src = pkgs.fetchFromGitHub {
      owner = "xinux-org";
      repo = "xinux-plymouth-theme";
      rev = "6ccd64447719fd2c603f9ce29add09b1e1e66ac6";
      sha256 = "sha256-qnMbkbSriXFSt+3E++7TjDIF3qOVqZ4VVYwGjYgh6E4=";
    };
    mac-style-load = pkgs.callPackage mac-style-src {};
in {
  boot = {
    plymouth = {
      enable = true;
      theme = "mac-style";
      themePackages = [ mac-style-load ];
    };
  };
}
```

## Acknowledgments
* [Based on MacOs style](https://www.gnome-look.org/p/2112595)
