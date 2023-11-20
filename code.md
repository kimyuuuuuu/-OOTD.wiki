import React, { Component} from 'react';
import { View,Text,Image, Dimensions} from 'react-native';
import { styles } from "../../styles/home";
import Swiper from 'react-native-web-swiper';

class Home extends Component {
    constructor(props) {
        super(props);
        this.state = {
            images: [
              "https://source.unsplash.com/1024x768/?nature",
              "https://source.unsplash.com/1024x768/?water",
              "https://source.unsplash.com/1024x768/?girl",
              "https://source.unsplash.com/1024x768/?tree", 
            ],
          };
          
    }
    render() {
        const SCREEN_HEIGHT=Dimensions.get("window").height;
        return (
            <View style={styles.container}>
              <Text>Home</Text>
                  <View style={styles.slideImageView}>
                      <Swiper 
                        loop 
                        timeout={3}
                        //controlsEnabled={false}
                        containerStyle={{width:'100%',height:SCREEN_HEIGHT/4}}>
                        {this.state.images.map((item,i)=>
                            <View>
                                <Image  source={{ uri: item}} style={styles.allImagesImage}/>
                            </View>
                        )}
                    </Swiper>
               </View>
           </View>
        );
    }
}
export default Home;


옷을 상의와 하의로 나누어 저장하고 삭제하는 코드

import React, { Component } from 'react';
import { View, Text, TouchableOpacity, Image, FlatList } from 'react-native';
import RNFS from 'react-native-fs';

class ClothesApp extends Component {
  constructor(props) {
    super(props);
    this.state = {
      clothes: [], // 저장된 옷 목록 [{ type: 'top', uri: '...' }, { type: 'bottom', uri: '...' }]
    };
  }

  // 이미지 저장
  saveImage = async (type) => {
    const imagePath = `${RNFS.DocumentDirectoryPath}/${type}.jpg`; // 이미지 파일 경로
    const imageUrl = 'URL_TO_YOUR_IMAGE'; // 실제 이미지 URL로 교체

    try {
      const response = await RNFS.downloadFile({ fromUrl: imageUrl, toFile: imagePath });
      if (response.statusCode === 200) {
        this.addClothes({ type, uri: imagePath });
      } else {
        console.error('Failed to download image');
      }
    } catch (error) {
      console.error('Error downloading image', error);
    }
  };

  // 옷 추가
  addClothes = (clothingItem) => {
    this.setState((prevState) => ({
      clothes: [...prevState.clothes, clothingItem],
    }));
  };

  // 옷 삭제
  deleteClothes = async (index) => {
    const { type, uri } = this.state.clothes[index];
    await RNFS.unlink(uri); // 이미지 파일 삭제
    const newClothes = [...this.state.clothes];
    newClothes.splice(index, 1);
    this.setState({ clothes: newClothes });
  };

  render() {
    const tops = this.state.clothes.filter(item => item.type === 'top');
    const bottoms = this.state.clothes.filter(item => item.type === 'bottom');

    return (
      <View>
        <Text>Clothes Styling App</Text>
        
        {/* Save Top */}
        <TouchableOpacity onPress={() => this.saveImage('top')}>
          <Text>Add Top</Text>
        </TouchableOpacity>

        {/* Save Bottom */}
        <TouchableOpacity onPress={() => this.saveImage('bottom')}>
          <Text>Add Bottom</Text>
        </TouchableOpacity>

        {/* Display Tops */}
        <Text>Tops:</Text>
        <FlatList
          data={tops}
          renderItem={({ item, index }) => (
            <View>
              <Image source={{ uri: `file://${item.uri}` }} style={{ width: 100, height: 100 }} />
              <TouchableOpacity onPress={() => this.deleteClothes(index)}>
                <Text>Delete</Text>
              </TouchableOpacity>
            </View>
          )}
          keyExtractor={(item, index) => index.toString()}
        />

        {/* Display Bottoms */}
        <Text>Bottoms:</Text>
        <FlatList
          data={bottoms}
          renderItem={({ item, index }) => (
            <View>
              <Image source={{ uri: `file://${item.uri}` }} style={{ width: 100, height: 100 }} />
              <TouchableOpacity onPress={() => this.deleteClothes(index)}>
                <Text>Delete</Text>
              </TouchableOpacity>
            </View>
          )}
          keyExtractor={(item, index) => index.toString()}
        />
      </View>
    );
  }
}

export default ClothesApp;
