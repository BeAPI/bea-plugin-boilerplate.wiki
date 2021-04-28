# Context
By generating your plugin, by default, a block boilerplate is added.

# ACF Block Class

For better readability, place your ACF blocks in an Acf sub-folder in classes/Blocks.

```
// Acf Block Example
namespace BEAPI\Blocks\Acf;

use BEAPI\Blocks\Acf_Block;

class Block_Example extends Acf_Block {
	public function get_slug(): string {
		return 'offices';
	}

	public function get_block_args(): array {
		return [
			'title' => 'Offices list',
		];
	}

	public function get_block_data( array $block, $content = '', $is_preview = false, $post_id = 0 ): array {
		$data = parent::get_block_data( $block, $content, $is_preview, $post_id );

		return wp_parse_args(
			[
				'block_offices'    => get_field('xxxx', $block['id'],
				'block_title' => get_field('ddd', $block['id'],
			],
			$data
		);
	}

	public function validate( array $block, $content = '', $is_preview = false, $post_id = 0 ): \WP_Error {
		$errors = new \WP_Error();
		if ( empty( get_field( 'block_title', $block['id'] ) ) ) {
			$errors->add( '', 'Vous devez contribuer un titre' );
		}

                return $errors;
	}
}
```

# Methods

## get_slug

This method is required to register your block.
A unique name that identifies the block (without namespace). For example ‘offices’. 
Note: A block name can only contain lowercase alphanumeric characters and dashes, and must begin with a letter.

Example
```
        public function get_slug(): string {
		return 'offices';
	}
```

## get_block_args

This method is required to parse with default args.
Array of arguments for registering a block type.

If you want to apply a default configuration on all your ACF blocks, you can modify this default args ( https://github.com/BeAPI/bea-plugin-boilerplate/blob/master/classes/Blocks/Acf_Block.php#L43 ) to modify category for example.
```
[
				'title'    => $this->get_slug(),
				'category' => 'common',
				'mode'     => 'auto',
				'example'  => [
					'attributes' => [
						'mode' => 'preview',
						'data' => [
							'is_preview' => true,
						],
					],
				],
			]
```

Example to override title in my block
```
	public function get_block_args(): array {
		return [
			'title' => 'Offices list',
		];
	}
```

## get_block_data

This method is the most important, all data recovery must be done in this method which will inject the data into the template.
All custom code, calculations, etc. should be located here.
No custom code should be in your template.

Example
```
	public function get_block_data( array $block, $content = '', $is_preview = false, $post_id = 0 ): array {
		$data = parent::get_block_data( $block, $content, $is_preview, $post_id );

		return wp_parse_args(
			[
				'block_subtitle'          => get_field( 'block_subtitle', $block['id'] ),
				'block_title'             => get_field( 'block_title', $block['id'] ),
				'block_content'           => get_field( 'block_content', $block['id'] ),
				'block_product_link'      => get_field( 'block_product_link', $block['id'] ),
				'block_solution_link'     => get_field( 'block_solution_link', $block['id'] ),
				'block_bg_image'          => get_field( 'block_image', $block['id'] ),
				'block_background_enable' => get_field( 'block_background_enable', $block['id'] ),
			],
			$data
		);
	}
```


## validate

This method is used to check the mandatory fields for the contributor and display an error in the back office.

Example 
```
	public function validate( array $block, $content = '', $is_preview = false, $post_id = 0 ): \WP_Error {
		$errors = new \WP_Error();
		if ( empty( get_field( 'block_title', $block['id'] ) ) ) {
			$errors->add( '', 'Title is required' );
		}

		$link_product = get_field( 'block_product_link', $block['id'] );
		if ( isset( $link_product['url'] ) && empty( $link_product['title'] ) ) {
			$errors->add( '', 'Label of CTA is required' );
		}

		return $errors;
	}
```