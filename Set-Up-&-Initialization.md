# Requirements
Aether Framework is written in `C++ 17` and for now, the it has been compiled only to `Windows x32 & x64` and using `Microsoft Visual Studio Compiler`.

# Set Up
First of all, download the library using the link from README.md file. The folder should contain `include` and `bin` directories.
Inside the bin folder, you will find all of the libraries needed for the framework to compile. Aether Framework itself comes with both Debug and Release builds.
### Project
- Create a new project in **Visual Studio** and open **Project Properties**
- **[Configuration Properties/General]** Set it's C++ standard to at least `ISO C++17`
- **[C/C++/General]** Add an additional include directory `Your\Directory\Aether Framework\include\`, so that the framework's `include` folder is there 
- **[Linker/General]** Add an additional library directory, where you will put all the `.lib` files 
- **[Linker/Input]** Add `AetherFramework-x32-Debug.lib;openal32.lib;libsndfile-1.lib;freetype.lib;glfw3.lib;opengl32.lib;kernel32.lib;user32.lib;gdi32.lib;` to additional dependencies, For win32 and 64, there are two debug builds: `AetherFramework-x32-Debug.lib` and `AetherFramework-x64-Debug.lib`, you can also use `AetherFramework-x$(PlatformArchitecture)-$(Configuration).lib` macro for all modes
- And for the last thing: remember to put the `.dll` files into your output directory, so that the `.exe` files are with them

# Simplest Project
```cpp

#include <Aether.hpp>

struct MyLayer : public ae::Layer {
	ae::Sprite sprite;

	MyLayer() {

		// set sprite's size (Sprite can detect it automaticly depending on the texture size, but it's always better to set it manually)
		sprite.SetSize(ae::Vector2f(500.f, 500.f));

		// retrieve a reference to the texture from AssetManager, and tell the sprite to use it
		ae::Texture& texture = ae::AssetManager.GetTexture("my_texture");
		sprite.SetTexture(texture);
	}

	virtual void Draw() override {
		sprite.Draw();
	}
	virtual void HandleEvent(ae::Event& event) override {

		// dispatch the event
		// if the event is EventContextClosed, close the application
		event.Dispatch<ae::EventContextClosed>(
			[](auto& event) -> bool {
				ae::Application.Close();

				// the event has been handled by this layer, no need to pass it to the next
				return true;
			}
		);
	}
};
struct MyScene : public ae::Scene {
	MyLayer* layer;

	MyScene() {

		// load assets to use them later
		ae::AssetManager.LoadTexture("my_texture", "my_texture.png");

		// create a new layer on top
		layer = &ae::LayerManager.CreateLayer<MyLayer>(true);
	}

	~MyScene() {

		// destroy scene's layer
		ae::LayerManager.RemoveLayer(*layer);
	}

	virtual void Update() override {

		// update the application
		// this function is called every frame after the input handling
		float some_normalized_value = sin(ae::Application.GetRunTime().GetSeconds()) / 2.f + 0.5f;

		ae::Color color = ae::Color::Black;
		color.g = 255 * some_normalized_value;

		layer->sprite.SetColor(color);
	}
};

int main()
{
	// intitialize the application and create a window of size (800, 600) and title "Aether Window!"
	ae::Application.Initialize(ae::Vector2f(800.f, 600.f), "Aether Window!");

	// register the scene
	ae::SceneId my_scene_id = ae::SceneManager.RegisterScene<MyScene>();

	// tell the framework, that you want to start(or change) a new scene when possible
	ae::SceneManager.NextScene(my_scene_id);

	// run the application
	ae::Application.Run();
}
```